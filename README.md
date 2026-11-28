# dsci522-dockerfile-practice

Practice for DSCI 522 Milestone 2: build a Docker image from a Dockerfile and
publish it to Docker Hub with GitHub Actions.

- GitHub: https://github.com/harshil2sharma/dsci522-dockerfile-practice
- Docker Hub: https://hub.docker.com/r/harshiil/dsci522-dockerfile-practice

## What's in this repository

| File | Purpose |
| --- | --- |
| `pyproject.toml` | Project definition with `cowsay==6.1` and `numpy==2.5.5`, both pinned to exact versions (`add-bounds = "exact"`) |
| `uv.lock` | Exact versions of every package, as resolved by uv |
| `.python-version` | Pins Python 3.14 |
| `Dockerfile` | Builds an Ubuntu 24.04 image and installs the locked packages with uv |
| `.github/workflows/publish-dockerhub.yml` | Builds the image and pushes it to Docker Hub |
| `.gitignore` | Keeps `.venv/` out of Git |

## Run it locally with uv

```bash
uv sync
uv run python -c "import cowsay, numpy; cowsay.cow(f'numpy says 1 + 2 + 3 = {numpy.sum([1, 2, 3])}')"
```

## Build and test the image

Open Docker Desktop, then:

```bash
docker build --tag dsci522-test .
docker run --rm dsci522-test uv run python -c \
  "import cowsay, numpy; cowsay.cow(f'numpy says 1 + 2 + 3 = {numpy.sum([1, 2, 3])}')"
```

If a cow talks to you, both packages are installed.

## Use the published image

```bash
docker pull harshiil/dsci522-dockerfile-practice:latest
docker run --rm harshiil/dsci522-dockerfile-practice:latest uv run python -c \
  "import cowsay, numpy; cowsay.cow(f'numpy says 1 + 2 + 3 = {numpy.sum([1, 2, 3])}')"
```

Each image is tagged `latest` and `sha-` plus the first 7 characters of the
commit ID it was built from.

## Publishing with GitHub Actions

The workflow runs when a push changes the `Dockerfile`, `uv.lock`, `renv.lock`
or the workflow file, or by hand from the Actions tab (Publish image to Docker
Hub > Run workflow). It logs in using two repository secrets:

- `DOCKER_USERNAME`: the Docker Hub username
- `DOCKER_PASSWORD`: a Docker Hub access token with Read & Write permissions

## Assignment checklist

- [x] Public GitHub repository named `dsci522-dockerfile-practice` with a README
- [x] uv project with `cowsay` and `numpy`, each pinned with `==`
- [x] Python 3.14 pinned in `.python-version`
- [x] `pyproject.toml`, `uv.lock` and `.python-version` committed; `.venv/` not committed
- [x] `Dockerfile` in the repository root
- [x] Image built and tested on my computer (the cow talked)
- [x] Docker Hub access token and the two GitHub secrets set up
- [x] Workflow file added at `.github/workflows/publish-dockerhub.yml`
- [x] GitHub Actions run finished with a green check mark
- [x] Docker Hub repository is public and shows the `latest` and `sha-` tags
