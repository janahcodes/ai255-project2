# AI 255 · Project 2: Put Your Site in a Box

*AI 255 Cloud Computing Concepts · Long Island University Brooklyn · Fall 2026 · Jana Saleh*

**Docker Hub:** https://hub.docker.com/r/janasaleh/mysite (tag `v1`)

The Project 1 page packed into an nginx container with a two-line Dockerfile.

```bash
docker run --rm -p 9090:80 janasaleh/mysite:v1
```

Then open http://localhost:9090.

To build it yourself, from the `site` folder:

```bash
docker build -t mysite:v1 .
```
