This guide covers getting a local development environment running, and running the tests, for every repository in the IN-CORE platform. It is the mechanical companion to [CONTRIBUTING.md](https://github.com/IN-CORE/IN-CORE/blob/main/CONTRIBUTING.md), which covers the process side ([GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow), branch naming, PR review, CLA).

Each repository section has the same five parts:

1. **Prerequisites**: runtimes and services you need before you start
2. **Setup**: from a clean clone
3. **Run it**: how to start the component locally
4. **Test it**: how to run the test suite
5. **After a dependency change**: what to regenerate, and what to commit

## Contents

- [Getting the source](#getting-the-source)
- [Shared prerequisites](#shared-prerequisites)
- [IN-CORE account and tokens](#in-core-account-and-tokens)
- Python libraries: [pyincore](https://github.com/IN-CORE/pyincore) · [pyincore-viz](https://github.com/IN-CORE/pyincore-viz) · [pyincore-data](https://github.com/IN-CORE/pyincore-data) · [pyincore-incubator](https://github.com/IN-CORE/pyincore-incubator)
- Python based services: [incore-auth](https://github.com/IN-CORE/incore-auth) · [plotting-service](https://github.com/IN-CORE/plotting-service) · [maestro-service](https://github.com/IN-CORE/maestro-service)
- Java based services: [incore-services](https://github.com/IN-CORE/incore-services)
- JavaScript/TypeScript based user interface: [incore-ui](https://github.com/IN-CORE/incore-ui) · [incore-studio](https://github.com/IN-CORE/incore-studio)
- Docs and infrastructure: [incore-docs](https://github.com/IN-CORE/incore-docs) · [incore-helm](https://github.com/IN-CORE/incore-helm) · [incore-lab](https://github.com/IN-CORE/incore-lab)

---

## Getting the source

This repository is a superproject that tracks several of the component repositories as git submodules. 

```bash
git clone --recurse-submodules https://github.com/IN-CORE/IN-CORE.git
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

12 repositories are tracked here as submodules: `incore-auth`, `incore-docs`, `incore-helm`, `incore-lab`, `incore-services`, `incore-studio`, `incore-ui`, `plotting-service`, `pyincore`, `pyincore-data`, `pyincore-incubator`, `pyincore-viz`. 

`maestro-service` is part of the platform but is **not** a submodule of this repository, and must be cloned separately:

```bash
git clone https://github.com/IN-CORE/maestro-service.git
```

All repositories use [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow): branch from `develop`, PR back into `develop`. The exception is this superproject, which currently has only `main`. Only admins can make contributions directly to the superproject. See also [CONTRIBUTING.md](CONTRIBUTING.md#workflow).

## Shared prerequisites

**You will not need all of these. Install what the repositories you are working on ask for.**


| Tool                                                                                                                                                                                            | Used by                                                                    | Notes                                                                                                                                                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html)** or **[micromamba](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html)** | all Python repos                                                           | conda is the officially supported installation path for the pyincore family. CI uses micromamba. [mamba](https://mamba.readthedocs.io/en/latest/installation/mamba-installation.html) is a drop-in faster replacement for conda if you prefer it. |
| **Python 3.11+**                                                                                                                                                                                | `pyincore, pyincore-viz, pyincore-data`                                    | `pyincore` sets `python_requires=">=3.11"`; CI tests 3.11, 3.12, 3.13.                                                                                                                                                                            |
| **Python 3.9**                                                                                                                                                                                  | `pyincore-incubator`, `maestro-service`                                    | Older pins; see [Known problems](#known-problems).                                                                                                                                                                                                |
| **GDAL C library**                                                                                                                                                                              | `pyincore`, `pyincore-viz`, `pyincore-incubator`                           | Only needed for the (unsupported) pip install path. On Ubuntu: `gdal-bin`, `libgdal-dev`. Conda pulls this in for you.                                                                                                                            |
| **Ipopt**                                                                                                                                                                                       | `pyincore`                                                                 | Required by the CGE analyses. Comes from the `ipopt>=3.11` conda dependency.                                                                                                                                                                      |
| **pre-commit**                                                                                                                                                                                  | `pyincore`, `pyincore-viz`, `pyincore-data`, `pyincore-incubator`          | `brew install pre-commit` or `pip install pre-commit`.                                                                                                                                                                                            |
| **JDK 11**                                                                                                                                                                                      | `incore-services`                                                          | CI uses Zulu 11. The Gradle build sets source/target compatibility to 11.                                                                                                                                                                         |
| **Node 18+**                                                                                                                                                                                    | `incore-studio`                                                            | `engines` requires node >= 16; CI builds on 18.                                                                                                                                                                                                   |
| **Node 12–14**                                                                                                                                                                                  | `incore-ui`                                                                | CI builds on 12 and 14 only; see [Known problems](#known-problems).                                                                                                                                                                               |
| **Poetry**                                                                                                                                                                                      | `maestro-service`                                                          | `pip install poetry`                                                                                                                                                                                                                              |
| **Docker**                                                                                                                                                                                      | every repo                                                                 | Every component ships a Dockerfile; several are easiest to run this way.                                                                                                                                                                          |
| **MongoDB**                                                                                                                                                                                     | `incore-services`, `incore-auth`                                           |                                                                                                                                                                                                                                                   |
| **PostgreSQL**                                                                                                                                                                                  | `maestro-service`, `incore-services` (GeoServer-backed dataset publishing) |                                                                                                                                                                                                                                                   |
| **Helm 3 + a Kubernetes cluster**                                                                                                                                                               | `incore-helm`                                                              |                                                                                                                                                                                                                                                   |


## IN-CORE account and tokens

Most of the Python repositories talk to the IN-CORE web services, and their tests authenticate against the **dev** deployment.

1. Create an IN-CORE account: [https://tools.in-core.org/](https://tools.in-core.org/) (sign-up link can also be found in [CONTRIBUTING.md](CONTRIBUTING.md#upload-data)).
2. `pyincore` caches tokens under `~/.incore/`. `IncoreClient` creates this directory on first use and writes one token file per service URL.
3. `pyincore`'s test suite does **not** use the cache. `tests/conftest.py` reads `tests/pyincore/.incorepw`, a two-line file containing a JWT and the key to decode it, and uses the credentials inside to log into `INCORE_API_DEV_URL`. In CI this file is written from the `PYTEST_USER_TOKEN` secret. Ask in the `#in-core-dev-team` Slack channel for the equivalent for local runs. **Do not commit this file.**

---

## incore-docs

Sources for the IN-CORE manual (Jupyter Book), the pyIncore example notebooks, and the Swagger technical reference.

### 1. Prerequisites

conda, Python 3.9+, or just Docker.

### 2. Setup

```bash
cd incore-docs/manual_jb
conda create -n incore_docs python=3.9
conda activate incore_docs
pip install -r requirements.txt
```

`requirements.txt` pins `jupyter-book==0.15.1` and `sphinx-book-theme>=0.1.4`. The repository README suggests `conda install -c conda-forge jupyter-book` instead; prefer `requirements.txt`, since that is what the Dockerfile and CI use.

### 3. Run it

```bash
cd manual_jb
jupyter-book build content
```

Then open `content/_build/html/index.html`. `jupyter-book clean content` empties the build directory.

Via Docker, which is what CI builds:

```bash
cd manual_jb
docker build -t doc_test .
docker run --rm -p 80:80 --name doctest doc_test:latest
# http://localhost/doc/incore/
```

The Swagger API reference is a separate image built from `restapi/`.

### 4. After a dependency change

`manual_jb/requirements.txt` is authoritative. Edit it, reinstall, and rebuild from clean;Jupyter Book caches aggressively and a stale `_build` will hide a breakage:

```bash
pip install -r requirements.txt --upgrade
jupyter-book clean content
jupyter-book build content
```

The manual's version number lives in `manual_jb/content/_config.yml` and the API reference's in `restapi/data.json`; CI reads both to compute image tags.