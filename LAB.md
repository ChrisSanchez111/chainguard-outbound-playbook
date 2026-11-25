# Hands-On Lab: Testing a Hardened Image Myself

I wanted to test a hardened-image vendor's claims before pitching them to security engineers. I scanned the standard nginx image and the vendor's hardened nginx image with the same tool and compared the results. Date: November 9, 2026.

## Setup

I ran this in a GitHub Codespace on this repo, which comes with Docker installed.

- Scanner: Grype v0.121.2, a free open source tool from Anchore
- Images: `nginx:latest` from Docker Hub and `<vendor-registry>/nginx:latest`
- The hardened image pulled without a login

## Results

| | Stock nginx | Hardened nginx |
|---|---|---|
| Size on disk | 243 MB | 29.4 MB |
| Packages | 153 | 23 |
| Executables | 833 | 32 |
| Files | 3,237 | 107 |
| Scanner matches | 355 | 1 |
| Unique vulnerabilities | 191 | 1 |
| Critical (unique) | 10 | 0 |
| High (unique) | 57 | 1 |
| Medium (unique) | 47 | 0 |
| Low (unique) | 8 | 0 |
| Negligible (unique) | 68 | 0 |
| Unknown (unique) | 1 | 0 |
| Matches with a fix available | 3 of 355 | 0 of 1 |
| Shell at `/bin/sh` | Yes | No (`no such file or directory`) |
| Default user | Not set, so root | 65532 (non-root) |

I then started the hardened image and sent it a request. It returned `HTTP/1.1 200 OK`.

## What I learned

1. The hardened image has 23 packages to stock's 153, and it's 88% smaller. Fewer packages meant fewer findings.
2. Only 3 of the 355 stock matches showed a fix available. If a prospect says "we patch base images ourselves," I'd ask what they do about the findings with no patch.
3. The hardened image has no shell and doesn't run as root by default.
4. The hardened image still had one High: CVE-2026-84243 in glibc. It went public on October 30, about 10 days before my scan. An attacker needs local access to use it, the scan put the chance of exploitation at 0.3%, and Debian's tracker still listed it as unfixed. New flaws like this will keep showing up, so I'd talk about how fast the vendor fixes them along with the scan results.

## Limits

I only tested one image, so I wouldn't quote this as a benchmark. It came out better than the vendor's published average reduction. 68 of the stock findings are rated Negligible. A customer's images also have their own code on top, so the real test is a scan of their images.

## How I'd explain it to a buyer

"I scanned stock nginx and our hardened nginx. Stock had 67 critical and high findings. The hardened one had 1. Can we run the same comparison on your images?"

## Commands, for anyone repeating this

```
curl -sSfL https://raw.githubusercontent.com/anchore/grype/main/install.sh | sudo sh -s -- -b /usr/local/bin

docker pull nginx:latest
docker pull <vendor-registry>/nginx:latest
docker images | grep nginx

scan() { grype "$1" -o json | jq -r '.matches[].vulnerability | "\(.severity) \(.id)"' | sort -u | cut -d' ' -f1 | sort | uniq -c; }
scan nginx:latest
scan <vendor-registry>/nginx:latest

docker run --rm --entrypoint /bin/sh nginx:latest -c 'echo stock has a shell'
docker run --rm --entrypoint /bin/sh <vendor-registry>/nginx:latest -c 'echo hardened has a shell'

docker inspect --format 'stock user=[{{.Config.User}}]' nginx:latest
docker inspect --format 'hardened user=[{{.Config.User}}]' <vendor-registry>/nginx:latest

docker run -d --name hardened -p 8080:8080 <vendor-registry>/nginx:latest
curl -sI localhost:8080 | head -1
docker rm -f hardened
```

Sources: [Grype](https://github.com/anchore/grype) · [Debian tracker: CVE-2026-84243](https://security-tracker.debian.org/tracker/CVE-2026-84243)
