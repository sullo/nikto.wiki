Official Nikto images are published to Docker Hub and the GitHub Container Registry. Prefer pulling a published image unless you need a local build.

**Images**

| Registry | Image |
| --- | --- |
| [Docker Hub](https://hub.docker.com/r/hackllc/nikto) | `hackllc/nikto` |
| GitHub Container Registry | `ghcr.io/sullo/nikto` |

**Tags**

| Tag | Meaning |
| --- | --- |
| `latest` | Newest tagged release (`v*`) |
| `rolling` | Latest build from the default branch |
| `2.6.1`, `2.6`, etc. | Pinned release version |
| `sha-<commit>` | Exact commit build |

Examples below use Docker Hub (`hackllc/nikto`). For GHCR, substitute `ghcr.io/sullo/nikto`.

**Install (pull)**

```
docker pull hackllc/nikto:latest
```

Or the tip of the development branch:

```
docker pull hackllc/nikto:rolling
```

**Run**

The image entrypoint is `nikto.pl`, so pass Nikto options directly after the image name. `--rm` removes the container when it exits.

Help:

```
docker run --rm hackllc/nikto:latest
```

Basic scan:

```
docker run --rm hackllc/nikto:latest -h http://www.example.com
```

Save a report on the host by mounting a directory (the container user writes under `/tmp` in the examples below):

```
docker run --rm -v "$(pwd):/tmp" hackllc/nikto:latest -h http://www.example.com -o /tmp/out.json
```

On Windows PowerShell, mount the current directory like:

```
docker run --rm -v ${PWD}:/tmp hackllc/nikto:latest -h http://www.example.com -o /tmp/out.json
```

All normal Nikto options work the same as a local install — see [[Annotated Option List]] and [[Basic Testing]].

**Build from source (optional)**

```
git clone https://github.com/sullo/nikto.git
cd nikto
docker build -t hackllc/nikto .
docker run --rm hackllc/nikto -h http://www.example.com
```

The Dockerfile lives at https://github.com/sullo/nikto/blob/master/Dockerfile.
