# ShapeBit Website

This repository contains the ShapeBit OS landing page, Jekyll layout, and
GitHub Pages deployment.

Documentation content is maintained in
[`guide/` of the OS repository](https://github.com/shapebit-software/os/tree/main/guide)
and published under [shapebit.software/docs/](https://shapebit.software/docs/).
The OS's development installer, `tools/dev/setup/install.sh`, is published as
[shapebit.software/dev](https://shapebit.software/dev), for
`curl -fsSL https://shapebit.software/dev | bash`.
Published page paths are normalized to lowercase, for example
`/docs/install/`. The site landing page is maintained in this repository.

## Local development

Install [mise](https://mise.jdx.dev/), then run:

```bash
mise install
mise run serve
```

This serves the site at `http://localhost:4000/`, with the documentation from a
checkout of the OS repository at `../os`. Set `OS_DOCS` to use another path.
