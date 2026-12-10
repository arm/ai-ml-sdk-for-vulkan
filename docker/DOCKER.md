# Build The Docker Image

Build the Docker image from the SDK repository root:

```sh
docker build --tag ml-sdk-image --file docker/Dockerfile \
  --build-arg "user=$(whoami)" --build-arg "uid=$(id -u)" .
```

The image uses `uv` 0.13.4 to install the pinned dependencies in
`docker/requirements.txt`. This supplies CMake 3.31.x and Ninja 1.11.x from
PyPI before building the other tools from source.
Documentation builds consume committed SVGs and need no diagram renderer.
Mermaid sources are committed beside their SVGs; regeneration is a manual step
using external rendering tools.

The component manifests declare the minimum versions. The Docker requirements
generator restricts the image to those release series and records exact versions.

The requirements file includes the SDK and the runtime, optional feature, build, test, and tooling dependencies
declared by all five components. It resolves one Python 3.12 Linux environment
from their declarations; each component's `uv.lock` still governs its own
development environment. When a component dependency changes, regenerate the
image requirements from the SDK root of a complete manifest checkout:

```sh
python docker/update_requirements.py
python docker/update_requirements.py --check
```

Both commands resolve against the package index with Python 3.12. `--check`
compares the complete pinned output. Existing compatible pins are preserved to
avoid unrelated dependency updates. Pass `--upgrade` to refresh all packages,
or `--python PATH` if Python 3.12 is not on your PATH.

Commit the updated `docker/requirements.txt` in the SDK root repository. The
public image build uses this file because it checks out only the root repository.
