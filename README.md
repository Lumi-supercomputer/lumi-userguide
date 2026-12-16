# LUMI Docs

This repository contains master data for the [LUMI documentation][1] which
is in sync with 'production' branch. This documentation is written in Markdown which
is converted to HTML/CSS/JS with the mkdocs static site generator. The
documentation is themed with mkdocs-material + LUMI customization.

[1]: https://docs.lumi-supercomputer.eu

- [Create Issue](#creating-issues)
- [Building](#building)
  - [Edit with live preview](#edit-with-live-preview)
  - [Build a Docker Image](#build-a-docker-image) 
  - [Generate the static site](#generate-the-static-site)


## Improving the documentation

If you find that anything is wrong, badly written or missing, please
help us to fix it. We try to make this guide as good as possible. We
appreciate your help.

You can help by creating issues or contributing directly.

### Creating Issues
The easiest way to create issues is to go to a page that you want to
create an issue about, and click 'File a bug report for this article'. More
general issues can be submitted through GitHubs [Issues tab][2].

Creating an Issue requires a GitHub account.

[2]: https://github.com/Lumi-supercomputer/docs/issues

### Contributing

See [CONTRIBUTING.MD](CONTRIBUTING.MD) for instructions on how to contribute to the documentation.

## Building

The first step to build a local copy of the LUMI documentation is to clone
the git repository.

```sh
git clone git@github.com:Lumi-supercomputer/lumi-userguide.git
cd lumi-userguide
```

The next step is to set up your environment by creating a python virtual
environment and to activate it.

```sh
python3 -m venv venv
source venv/bin/activate
```

Once the virtual environment is ready, you can install the needed
dependencies.

```sh
pip install --no-deps -r requirements.txt
```

### Edit with live preview

With the appropriate python environment activated, go to the root
directory of the repository (where the `properdocs.yml` file is located) and run

```sh
properdocs serve
```

This command will start a live-reloading local web server that can be accessed
in a web browser via http://127.0.0.1:8000. The local web server will
automatically re-render and reload the site when you edit the documentation. Add
`--dirty` for a quicker reload.

### Generate the static site

To build a self-contained directory containing the full website run:

```
properdocs build
```

The generated files will be located in the `site/` directory.

### Run in a container

You can also run build the container image to run the application. The script
[development/build-image](development/build-image) builds the builder image
and then uses that to build the final container image.

```console
$ development/build-image
...

Build successful.

Run image with
  podman run --rm --publish 127.0.0.1:8000:8000 --name lumi-docs localhost/lumi-docs:latest

Access site at
  http://127.0.0.1:8000/
```

Once running, point your web browser to the address shown. To stop and remove the
container, activate the terminal and press CTRL+C. Or with `podman kill lumi-docs`
from another terminal window/tab/split.
