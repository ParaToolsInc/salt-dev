---
name: build
description: Build salt-dev Docker container images (base and devtools) via buildx with the salt-8cpu builder. Creates the builder if missing.
disable-model-invocation: true
---

## Current State
- Branch: !`git branch --show-current`
- Tag at HEAD: !`git tag --points-at HEAD`
- CI build args: !`rg -o -m1 'AVAIL_MEM_KB=[0-9]+' .github/workflows/CI.yml`

Build the project Docker images:

1. Run `./lint.sh` -- abort if any check fails
2. Ensure the `salt-8cpu` builder exists:
   - Check: `docker buildx inspect salt-8cpu 2>/dev/null`
   - If missing, create and constrain to 8 CPUs:
     ```bash
     docker buildx create --name salt-8cpu --driver docker-container --driver-opt default-load=true
     docker buildx inspect --bootstrap salt-8cpu
     docker update --cpus 8 "$(docker ps -qf 'name=buildx_buildkit_salt-8cpu')"
     ```
   - Check memory: `docker info --format '{{.MemTotal}}'` -- warn user if < 22 GB
3. Build base image, reusing CI's GHCR layer cache. `<ref>` is the branch, or
   the tag at HEAD if HEAD is detached, with `/` replaced by `-` (CI's
   `GITHUB_REF_NAME` cache tag naming).
   `AVAIL_MEM_KB` must match CI (see Current State); ARG values are part of the
   LLVM step's cache key, so the Dockerfile default misses the LLVM layer.
   - First run `docker buildx build --builder salt-8cpu --check .` -- abort
     if it fails (parses with the `# syntax=` frontend; no RUN steps execute)
   ```bash
   docker buildx build --builder salt-8cpu --pull \
     --build-arg AVAIL_MEM_KB=<CI value> \
     --cache-from type=registry,ref=ghcr.io/paratoolsinc/salt-dev:buildcache \
     --cache-from type=registry,ref=ghcr.io/paratoolsinc/salt-dev:buildcache-<ref> \
     --progress=plain -t salt-dev --load .
   ```
   - A missing `buildcache-<ref>` only warns; the build continues.
   - Warm check: the `build-llvm` step shows `CACHED`. If ninja starts
     compiling LLVM, tell the user the registry cache missed.
4. If $ARGUMENTS contains "devtools" or "all":
   - First run `docker buildx build --builder salt-8cpu --check -f Dockerfile.devtools .`
     -- abort if it fails
   - Build devtools. `<base tag>` is `<ref>` on a branch, or the tag
     without its leading `v` if HEAD is detached (CI's `BASE_TAG`). The base
     layer must match CI's for the cache to hit. If `paratools/salt-dev:<base tag>` is not
     published, omit `BASE_TAG` (defaults to `latest`) and expect a miss.
     ```bash
     docker buildx build --builder salt-8cpu -f Dockerfile.devtools \
       --build-arg BASE_TAG=<base tag> \
       --cache-from type=registry,ref=ghcr.io/paratoolsinc/salt-dev-tools:buildcache \
       --cache-from type=registry,ref=ghcr.io/paratoolsinc/salt-dev-tools:buildcache-<ref> \
       -t salt-dev-tools --load .
     ```
   - Smoke test the tools copied from pinned image stages:
     `docker run --rm salt-dev-tools bash -c 'actionlint --version && shellcheck --version'`
5. Report build success/failure and image sizes via `docker images | grep salt-dev`
6. If $ARGUMENTS contains "intel" or "ifx":
   - `docker run -it --name salt-ifx salt-dev-tools install-intel-ifx.sh --trust-intel-repo`
   - **Reset CMD** (docker commit inherits the running command): `docker commit --change='CMD ["/bin/bash"]' salt-ifx salt-dev-tools:intel-<version>`
   - `docker rm salt-ifx`
