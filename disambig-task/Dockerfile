FROM public.ecr.aws/d3j8x8q7/olympus-base:latest

WORKDIR /app

COPY . .

# Every dependency the test suite needs, pinned exactly, so the image resolves to
# the same versions on every build and works with no network at run time.
RUN python -m pip install --no-cache-dir \
    "attrs==26.1.0" \
    "typing_extensions==4.15.0" \
    "pytest==9.0.3" \
    "hypothesis==6.165.3" \
    "pytest-xdist==3.8.0" \
    "pytest-benchmark==5.2.3" \
    "immutables==0.21"

# The editable install is deliberate. `cattrs` lives under /app/src rather than at
# the repo root, so without it `import cattrs` only resolves when PYTHONPATH is
# set; editable mode makes edits under /app/src live for every Python entry point
# from any working directory, which is what a dev image wants. `--no-deps` is
# equally deliberate: every dependency is pinned above, and resolving them again
# here would let pip replace those pins with newer releases. The package version
# normally comes from git tags, which aren't available in the image, hence the
# pretend version.
#
# Tests are run with `python -m pytest tests/` from /app, or via `./test.sh`.
ENV SETUPTOOLS_SCM_PRETEND_VERSION=26.2.0
RUN python -m pip install --no-cache-dir --no-deps -e .

CMD ["/bin/bash"]
