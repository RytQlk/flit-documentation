# Third-party licenses for Flit

The **0.1.0-beta.7** release uses the dependency declarations audited at Flit revision
`42732d27a390c340dfb4674701c5533f7a8d64d1`, and its LiteLLM submodule
`0d4647caf1301c19e107386c013a534fa86cb352`.

- [Flit Python requirements](#python-packages) include web, gateway and benchmark dependencies.
- [Flit UI](#user-interface-and-build-dependencies) covers 382 npm lockfile entries.
- [LiteLLM inventory](licenses/LITELLM.md) covers 462 Python lockfile entries,
  47 [admin agent](https://github.com/BerriAI/litellm-admin-agent/blob/5661c805ce479a0cf11b842ea133cf8d22cd7e34/LICENSE)
  requirements and 867 dashboard npm lockfile entries.

## Scope and outstanding checks

The lists include build, development, optional and platform-specific packages.
They do not establish what shipped in any particular image. Base operating
system packages, dynamically downloaded binaries and unpinned transitive
dependencies require a separate check against the installed environment.

- **Lunary 1.4.36 and 1.4.37** have no license declaration in PyPI metadata
  or license file in the inspected wheels. Confirm applicable terms before
  distributing either version.
- **Azure SDK** requirements use ranges. Check resolved versions and their
  dependencies for each build. Redis server terms also depend on the version.
- **License notices** accompany selected components. For redistribution,
  check the actual bundled files for additional attribution and source
  obligations, including LGPL components and packages with multiple licenses.

The [repository license](LICENSE) preserves third-party rights. The
[component notices](licenses/NOTICES.md) include copyright statements,
license texts, and separate entries for benchmark-only assets.

## Build tools and services

| Component | License |
| --- | --- |
| [Node.js 20](https://github.com/nodejs/node/blob/v20.x/LICENSE) | MIT with separate bundled notices |
| [Node.js 24.19](https://github.com/nodejs/node/blob/v24.x/LICENSE) | MIT with separate bundled notices (LiteLLM dashboard build) |
| [npm CLI](https://github.com/npm/cli/blob/latest/LICENSE) | Artistic-2.0 with separately licensed dependencies |
| [pip](https://github.com/pypa/pip/blob/main/LICENSE.txt) | MIT |
| [uv 0.11.7](https://github.com/astral-sh/uv/tree/0.11.7) | Apache-2.0 OR MIT |
| [PgBouncer 1.26.0](https://github.com/pgbouncer/pgbouncer/blob/master/COPYRIGHT) | ISC-style license |
| [LiteLLM admin agent](https://github.com/BerriAI/litellm-admin-agent/blob/5661c805ce479a0cf11b842ea133cf8d22cd7e34/LICENSE) | MIT |
| [LiteLLM admin MCP](https://github.com/BerriAI/liteadmin-mcp/blob/d35ec9c19c117d4c50cc1eccf6ce1296aac25a1a/LICENSE) | MIT |
| [Python 3.13](https://docs.python.org/3.13/license.html) | Python Software Foundation License and bundled notices |
| [LiteLLM 1.106.4](https://github.com/BerriAI/litellm/blob/main/LICENSE) | MIT for open-source code, excluding separately licensed enterprise code |
| [PostgreSQL 16](https://www.postgresql.org/about/licence/) | PostgreSQL License |
| [nginx 1.30.4](https://nginx.org/LICENSE) | BSD-2-Clause |
| [Microsoft Presidio 2.2.362](https://github.com/microsoft/presidio) | MIT |

**Redis server requires a version check.** The deployment uses the floating
tag `redis:7-alpine`. [Redis licensing](https://redis.io/legal/licenses/)
places versions through 7.2 under BSD-3-Clause and version 7.4 under
RSALv2 or SSPLv1. The latter are source-available terms. Check the deployed
image version before redistribution. The Python client is listed separately.

## Python packages

Python entries here and in the LiteLLM inventory use PyPI license
expressions, legacy declarations or classifiers, supplemented by upstream
notices and package files. Generic labels such as BSD leave the variant
unspecified. Comma-separated classifiers do not establish a licensing choice.
Version ranges reflect the source requirements.

| Package | Version or constraint | Source | License metadata |
| --- | --- | --- | --- |
| [fastapi](https://pypi.org/project/fastapi/0.136.3/) | `0.136.3` | Web | MIT |
| [httpx](https://pypi.org/project/httpx/0.28.1/) | `0.28.1` | Web | BSD-3-Clause |
| [uvicorn](https://pypi.org/project/uvicorn/0.33.0/) | `0.33.0` | Web | BSD-3-Clause |
| [cryptography](https://pypi.org/project/cryptography/48.0.1/) | `48.0.1` | Web | Apache-2.0 OR BSD-3-Clause |
| [asyncpg](https://pypi.org/project/asyncpg/0.31.0/) | `0.31.0` | Web | Apache-2.0 |
| [redis](https://pypi.org/project/redis/5.3.1/) | `5.3.1` | Web | MIT |
| [google-re2](https://pypi.org/project/google-re2/1.1.20251105/) | `1.1.20251105` | Web | BSD-3-Clause |
| [annotated-doc](https://pypi.org/project/annotated-doc/0.0.4/) | `0.0.4` | Web | MIT |
| [annotated-types](https://pypi.org/project/annotated-types/0.7.0/) | `0.7.0` | Web | MIT License |
| [anyio](https://pypi.org/project/anyio/4.14.2/) | `4.14.2` | Web | MIT |
| [certifi](https://pypi.org/project/certifi/2026.10.23/) | `2026.10.23` | Web | MPL-2.0 |
| [cffi](https://pypi.org/project/cffi/2.1.0/) | `2.1.0` | Web | MIT-0 |
| [click](https://pypi.org/project/click/8.4.2/) | `8.4.2` | Web | BSD-3-Clause |
| [h11](https://pypi.org/project/h11/0.16.0/) | `0.16.0` | Web | MIT |
| [httpcore](https://pypi.org/project/httpcore/1.0.9/) | `1.0.9` | Web | BSD-3-Clause |
| [idna](https://pypi.org/project/idna/3.18/) | `3.18` | Web | BSD-3-Clause |
| [pycparser](https://pypi.org/project/pycparser/3.0/) | `3.0` | Web | BSD-3-Clause |
| [pydantic](https://pypi.org/project/pydantic/2.13.4/) | `2.13.4` | Web | MIT |
| [pydantic-core](https://pypi.org/project/pydantic-core/2.46.4/) | `2.46.4` | Web | MIT |
| [PyJWT](https://pypi.org/project/PyJWT/2.13.0/) | `2.13.0` | Web | MIT |
| [starlette](https://pypi.org/project/starlette/1.3.1/) | `1.3.1` | Web | BSD-3-Clause |
| [typing-extensions](https://pypi.org/project/typing-extensions/4.16.0/) | `4.16.0` | Web | PSF-2.0 |
| [typing-inspection](https://pypi.org/project/typing-inspection/0.4.2/) | `0.4.2` | Web | MIT |
| [azure-core](https://pypi.org/project/azure-core/) | `>=1.30,<2` | Gateway | MIT |
| [azure-search-documents](https://pypi.org/project/azure-search-documents/) | `>=11.6,<12` | Gateway | MIT |
| [asyncpg](https://pypi.org/project/asyncpg/0.31.0/) | `0.31.0` | Gateway | Apache-2.0 |
| [numpy](https://pypi.org/project/numpy/2.4.4/) | `2.4.4` | Gateway | BSD-3-Clause + bundled notices |
| [onnxruntime](https://pypi.org/project/onnxruntime/1.31.0/) | `1.31.0` | Gateway | MIT |
| [numpy](https://pypi.org/project/numpy/2.4.4/) | `2.4.4` | Benchmark | BSD-3-Clause + bundled notices |
| [onnx](https://pypi.org/project/onnx/1.23.2/) | `1.23.2` | Benchmark | Apache-2.0 |
| [onnxruntime](https://pypi.org/project/onnxruntime/1.31.0/) | `1.31.0` | Benchmark | MIT |
| [tokenizers](https://pypi.org/project/tokenizers/0.23.1/) | `0.23.1` | Benchmark | Apache-2.0 |
| [google-re2](https://pypi.org/project/google-re2/1.1.20251105/) | `1.1.20251105` | Gateway Dockerfile | BSD-3-Clause |
| [tokenizers](https://pypi.org/project/tokenizers/0.23.1/) | `0.23.1` | Gateway Dockerfile | Apache-2.0 |

## User interface and build dependencies

The following groups reproduce license declarations from the UI npm lockfile,
including development and optional packages. AND marks cumulative terms and
OR marks alternatives. A bare BSD declaration leaves the variant unspecified.
See the [font notices](licenses/NOTICES.md#overview-fonts-poppins-and-roboto)
for Poppins and Roboto under SIL OFL 1.1.

### (MIT AND Zlib)

- `pako@1.0.11`

### (MIT OR GPL-3.0-or-later)

- `jszip@3.10.1`

### (MPL-2.0 OR Apache-2.0)

- `dompurify@3.5.0`

### 0BSD

- `tslib@2.8.1`

### Apache-2.0

- `@chevrotain/cst-dts-gen@13.2.0`
- `@chevrotain/gast@13.2.0`
- `@chevrotain/regexp-to-ast@13.2.0`
- `@chevrotain/types@13.2.0`
- `@chevrotain/utils@13.2.0`
- `@img/sharp-darwin-arm64@0.34.5`
- `@img/sharp-darwin-x64@0.34.5`
- `@img/sharp-linux-arm64@0.34.5`
- `@img/sharp-linux-arm@0.34.5`
- `@img/sharp-linux-ppc64@0.34.5`
- `@img/sharp-linux-riscv64@0.34.5`
- `@img/sharp-linux-s390x@0.34.5`
- `@img/sharp-linux-x64@0.34.5`
- `@img/sharp-linuxmusl-arm64@0.34.5`
- `@img/sharp-linuxmusl-x64@0.34.5`
- `@internationalized/date@3.12.4`
- `@internationalized/number@3.6.9`
- `@internationalized/string@3.2.10`
- `@react-aria/focus@3.22.1`
- `@react-aria/interactions@3.28.1`
- `@react-types/shared@3.37.0`
- `@swc/helpers@0.5.15`
- `adler-32@1.3.1`
- `baseline-browser-mapping@2.10.44`
- `cfb@1.2.2`
- `chevrotain@13.2.0`
- `codepage@1.15.0`
- `crc-32@1.2.2`
- `detect-libc@2.1.2`
- `frac@1.1.2`
- `pdfjs-dist@6.2.108`
- `react-aria@3.53.1`
- `react-stately@3.51.0`
- `sharp@0.34.5`
- `ssf@0.11.2`
- `typescript@5.9.3`
- `wmf@1.0.2`
- `word@0.3.0`
- `xlsx@0.18.5`

### Apache-2.0 AND LGPL-3.0-or-later

- `@img/sharp-win32-arm64@0.34.5`
- `@img/sharp-win32-ia32@0.34.5`
- `@img/sharp-win32-x64@0.34.5`

### Apache-2.0 AND LGPL-3.0-or-later AND MIT

- `@img/sharp-wasm32@0.34.5`

### BSD

- `duck@0.1.12`

### BSD-2-Clause

- `dingbat-to-unicode@1.0.1`
- `entities@6.0.1`
- `lop@0.4.2`
- `mammoth@1.12.0`
- `option@0.2.4`

### BSD-3-Clause

- `d3-array@2.12.1`
- `d3-ease@3.0.2`
- `d3-path@1.0.9`
- `d3-sankey@0.12.3`
- `d3-shape@1.3.7`
- `highlight.js@11.11.1`
- `rw@1.3.3`
- `source-map-js@1.2.1`
- `sprintf-js@1.0.3`

### CC-BY-4.0

- `caniuse-lite@1.0.30001806`

### EPL-2.0 OR GPL-3.0-or-later

- `elkjs@0.12.2`

### ISC

- `@ungap/structured-clone@1.3.3`
- `d3-array@3.2.5`
- `d3-axis@3.0.1`
- `d3-brush@3.0.1`
- `d3-chord@3.0.2`
- `d3-color@3.1.1`
- `d3-contour@4.0.3`
- `d3-delaunay@6.0.6`
- `d3-dispatch@3.0.2`
- `d3-drag@3.0.1`
- `d3-dsv@3.0.2`
- `d3-fetch@3.0.2`
- `d3-force@3.0.1`
- `d3-format@3.1.3`
- `d3-geo@3.1.2`
- `d3-hierarchy@3.1.3`
- `d3-interpolate@3.0.2`
- `d3-path@3.1.1`
- `d3-polygon@3.0.2`
- `d3-quadtree@3.0.2`
- `d3-random@3.0.2`
- `d3-scale-chromatic@3.1.1`
- `d3-scale@4.0.3`
- `d3-selection@3.0.1`
- `d3-shape@3.2.1`
- `d3-time-format@4.1.1`
- `d3-time@3.1.1`
- `d3-timer@3.0.2`
- `d3-transition@3.0.2`
- `d3-zoom@3.0.1`
- `d3@7.9.2`
- `delaunator@5.1.0`
- `hast-util-from-dom@5.0.1`
- `inherits@2.0.4`
- `internmap@1.0.1`
- `internmap@2.0.3`
- `lucide-react@1.31.0`
- `picocolors@1.1.1`
- `semver@7.8.5`

### LGPL-3.0-or-later

- `@img/sharp-libvips-darwin-arm64@1.2.4`
- `@img/sharp-libvips-darwin-x64@1.2.4`
- `@img/sharp-libvips-linux-arm64@1.2.4`
- `@img/sharp-libvips-linux-arm@1.2.4`
- `@img/sharp-libvips-linux-ppc64@1.2.4`
- `@img/sharp-libvips-linux-riscv64@1.2.4`
- `@img/sharp-libvips-linux-s390x@1.2.4`
- `@img/sharp-libvips-linux-x64@1.2.4`
- `@img/sharp-libvips-linuxmusl-arm64@1.2.4`
- `@img/sharp-libvips-linuxmusl-x64@1.2.4`

### License missing from lockfile

- `khroma@2.1.0` — The [package README](https://www.npmjs.com/package/khroma?activeTab=code) states MIT © Fabio Spampinato, Andrew Maney.

### MIT

- `@antfu/install-pkg@2.1.0`
- `@braintree/sanitize-url@7.1.2`
- `@emnapi/runtime@1.11.2`
- `@floating-ui/core@1.8.0`
- `@floating-ui/dom@1.8.0`
- `@floating-ui/react-dom@2.1.9`
- `@floating-ui/react@0.26.28`
- `@floating-ui/utils@0.2.12`
- `@headlessui/react@2.2.10`
- `@iconify/types@2.0.0`
- `@iconify/utils@3.1.7`
- `@img/colour@1.1.0`
- `@mermaid-js/parser@2.0.1`
- `@napi-rs/canvas-android-arm64@1.0.3`
- `@napi-rs/canvas-darwin-arm64@1.0.3`
- `@napi-rs/canvas-darwin-x64@1.0.3`
- `@napi-rs/canvas-linux-arm-gnueabihf@1.0.3`
- `@napi-rs/canvas-linux-arm64-gnu@1.0.3`
- `@napi-rs/canvas-linux-arm64-musl@1.0.3`
- `@napi-rs/canvas-linux-riscv64-gnu@1.0.3`
- `@napi-rs/canvas-linux-x64-gnu@1.0.3`
- `@napi-rs/canvas-linux-x64-musl@1.0.3`
- `@napi-rs/canvas-win32-arm64-msvc@1.0.3`
- `@napi-rs/canvas-win32-x64-msvc@1.0.3`
- `@napi-rs/canvas@1.0.3`
- `@next/env@16.2.10`
- `@next/swc-darwin-arm64@16.2.10`
- `@next/swc-darwin-x64@16.2.10`
- `@next/swc-linux-arm64-gnu@16.2.10`
- `@next/swc-linux-arm64-musl@16.2.10`
- `@next/swc-linux-x64-gnu@16.2.10`
- `@next/swc-linux-x64-musl@16.2.10`
- `@next/swc-win32-arm64-msvc@16.2.10`
- `@next/swc-win32-x64-msvc@16.2.10`
- `@reduxjs/toolkit@2.15.0`
- `@standard-schema/spec@1.1.0`
- `@standard-schema/utils@0.3.0`
- `@tanstack/react-virtual@3.14.26`
- `@tanstack/virtual-core@3.19.11`
- `@types/d3-array@3.2.2`
- `@types/d3-axis@3.0.6`
- `@types/d3-brush@3.0.6`
- `@types/d3-chord@3.0.6`
- `@types/d3-color@3.1.3`
- `@types/d3-contour@3.0.6`
- `@types/d3-delaunay@6.0.4`
- `@types/d3-dispatch@3.0.7`
- `@types/d3-drag@3.0.7`
- `@types/d3-dsv@3.0.7`
- `@types/d3-ease@3.0.2`
- `@types/d3-fetch@3.0.7`
- `@types/d3-force@3.0.10`
- `@types/d3-format@3.0.4`
- `@types/d3-geo@3.1.1`
- `@types/d3-hierarchy@3.1.7`
- `@types/d3-interpolate@3.0.4`
- `@types/d3-path@3.1.1`
- `@types/d3-polygon@3.0.2`
- `@types/d3-quadtree@3.0.6`
- `@types/d3-random@3.0.4`
- `@types/d3-scale-chromatic@3.1.0`
- `@types/d3-scale@4.0.9`
- `@types/d3-selection@3.0.13`
- `@types/d3-shape@3.2.0`
- `@types/d3-time-format@4.0.3`
- `@types/d3-time@3.0.4`
- `@types/d3-timer@3.0.2`
- `@types/d3-transition@3.0.9`
- `@types/d3-zoom@3.0.9`
- `@types/d3@7.4.3`
- `@types/debug@4.1.13`
- `@types/estree-jsx@1.0.5`
- `@types/estree@1.0.9`
- `@types/geojson@7946.0.16`
- `@types/hast@3.0.5`
- `@types/katex@0.16.8`
- `@types/mdast@4.0.4`
- `@types/ms@2.1.0`
- `@types/node@26.1.1`
- `@types/react-dom@19.2.3`
- `@types/react@19.2.17`
- `@types/trusted-types@2.0.7`
- `@types/unist@2.0.11`
- `@types/unist@3.0.3`
- `@types/use-sync-external-store@0.0.6`
- `@upsetjs/venn.js@2.0.0`
- `@xmldom/xmldom@0.8.13`
- `argparse@1.0.10`
- `aria-hidden@1.2.6`
- `bail@2.0.2`
- `base64-js@1.5.1`
- `bluebird@3.4.7`
- `ccount@2.0.1`
- `character-entities-html4@2.1.0`
- `character-entities-legacy@3.0.0`
- `character-entities@2.0.2`
- `character-reference-invalid@2.0.1`
- `client-only@0.0.1`
- `clsx@2.1.1`
- `comma-separated-tokens@2.0.3`
- `commander@7.2.0`
- `commander@8.3.0`
- `core-util-is@1.0.3`
- `cose-base@1.0.3`
- `cose-base@2.2.0`
- `csstype@3.2.3`
- `cytoscape-cose-bilkent@4.1.0`
- `cytoscape-fcose@2.2.0`
- `cytoscape@3.35.0`
- `dagre-d3-es@7.0.14`
- `dayjs@1.11.23`
- `debug@4.4.3`
- `decimal.js-light@2.5.1`
- `decode-named-character-reference@1.3.0`
- `dequal@2.0.3`
- `devlop@1.1.0`
- `es-toolkit@1.53.2`
- `escape-string-regexp@5.0.0`
- `estree-util-is-identifier-name@3.0.0`
- `eventemitter3@5.0.4`
- `extend@3.0.2`
- `hachure-fill@0.5.2`
- `hast-util-from-html-isomorphic@2.0.0`
- `hast-util-from-html@2.0.3`
- `hast-util-from-parse5@8.0.3`
- `hast-util-is-element@3.0.0`
- `hast-util-parse-selector@4.0.0`
- `hast-util-to-jsx-runtime@2.3.6`
- `hast-util-to-text@4.0.2`
- `hast-util-whitespace@3.0.0`
- `hastscript@9.0.1`
- `html-url-attributes@3.0.1`
- `iconv-lite@0.6.3`
- `immediate@3.0.6`
- `immer@11.2.13`
- `import-meta-resolve@4.2.0`
- `inline-style-parser@0.2.7`
- `is-alphabetical@2.0.1`
- `is-alphanumerical@2.0.1`
- `is-decimal@2.0.1`
- `is-hexadecimal@2.0.1`
- `is-plain-obj@4.1.0`
- `isarray@1.0.0`
- `katex@0.16.47`
- `katex@0.18.3`
- `layout-base@1.0.2`
- `layout-base@2.0.1`
- `lie@3.3.0`
- `lodash-es@4.18.1`
- `longest-streak@3.1.0`
- `lowlight@3.3.0`
- `markdown-table@3.0.4`
- `marked@16.4.2`
- `mdast-util-find-and-replace@3.0.2`
- `mdast-util-from-markdown@2.0.3`
- `mdast-util-gfm-autolink-literal@2.0.1`
- `mdast-util-gfm-footnote@2.1.0`
- `mdast-util-gfm-strikethrough@2.0.0`
- `mdast-util-gfm-table@2.0.0`
- `mdast-util-gfm-task-list-item@2.0.0`
- `mdast-util-gfm@3.1.0`
- `mdast-util-math@3.0.0`
- `mdast-util-mdx-expression@2.0.1`
- `mdast-util-mdx-jsx@3.2.0`
- `mdast-util-mdxjs-esm@2.0.1`
- `mdast-util-phrasing@4.1.0`
- `mdast-util-to-hast@13.2.1`
- `mdast-util-to-markdown@2.1.2`
- `mdast-util-to-string@4.0.0`
- `mermaid@12.3.0`
- `micromark-core-commonmark@2.0.3`
- `micromark-extension-gfm-autolink-literal@2.1.0`
- `micromark-extension-gfm-footnote@2.1.0`
- `micromark-extension-gfm-strikethrough@2.1.0`
- `micromark-extension-gfm-table@2.1.1`
- `micromark-extension-gfm-tagfilter@2.0.0`
- `micromark-extension-gfm-task-list-item@2.1.0`
- `micromark-extension-gfm@3.0.0`
- `micromark-extension-math@3.1.0`
- `micromark-factory-destination@2.0.1`
- `micromark-factory-label@2.0.1`
- `micromark-factory-space@2.0.1`
- `micromark-factory-title@2.0.1`
- `micromark-factory-whitespace@2.0.1`
- `micromark-util-character@2.1.1`
- `micromark-util-chunked@2.0.1`
- `micromark-util-classify-character@2.0.1`
- `micromark-util-combine-extensions@2.0.1`
- `micromark-util-decode-numeric-character-reference@2.0.2`
- `micromark-util-decode-string@2.0.1`
- `micromark-util-encode@2.0.1`
- `micromark-util-html-tag-name@2.0.1`
- `micromark-util-normalize-identifier@2.0.1`
- `micromark-util-resolve-all@2.0.1`
- `micromark-util-sanitize-uri@2.0.1`
- `micromark-util-subtokenize@2.1.0`
- `micromark-util-symbol@2.0.1`
- `micromark-util-types@2.0.2`
- `micromark@4.0.2`
- `ms@2.1.3`
- `nanoid@3.3.16`
- `next@16.2.10`
- `package-manager-detector@1.9.0`
- `parse-entities@4.0.2`
- `parse5@7.3.0`
- `path-data-parser@0.1.0`
- `path-is-absolute@1.0.1`
- `points-on-curve@0.2.0`
- `points-on-path@0.2.1`
- `postcss@8.4.31`
- `process-nextick-args@2.0.1`
- `property-information@7.2.0`
- `react-dom@19.2.7`
- `react-is@19.2.7`
- `react-markdown@10.1.0`
- `react-redux@9.3.1`
- `react@19.2.7`
- `readable-stream@2.3.8`
- `recharts@3.11.1`
- `redux-thunk@3.1.0`
- `redux@5.0.1`
- `rehype-highlight@7.0.2`
- `rehype-katex@7.0.1`
- `remark-gfm@4.0.1`
- `remark-math@6.0.0`
- `remark-parse@11.0.0`
- `remark-rehype@11.1.2`
- `remark-stringify@11.0.0`
- `reselect@5.2.0`
- `roughjs@4.6.6`
- `safe-buffer@5.1.2`
- `safer-buffer@2.1.2`
- `scheduler@0.27.0`
- `setimmediate@1.0.5`
- `space-separated-tokens@2.0.2`
- `string_decoder@1.1.1`
- `stringify-entities@4.0.4`
- `style-to-js@1.1.21`
- `style-to-object@1.0.14`
- `styled-jsx@5.1.6`
- `stylis@4.4.0`
- `tabbable@6.5.2`
- `tiny-invariant@1.3.3`
- `tinyexec@1.4.0`
- `trim-lines@3.0.1`
- `trough@2.2.0`
- `ts-dedent@2.3.0`
- `underscore@1.13.8`
- `undici-types@8.3.0`
- `unified@11.0.5`
- `unist-util-find-after@5.0.0`
- `unist-util-is@6.0.1`
- `unist-util-position@5.0.0`
- `unist-util-remove-position@5.0.0`
- `unist-util-stringify-position@4.0.0`
- `unist-util-visit-parents@6.0.2`
- `unist-util-visit@5.1.0`
- `use-sync-external-store@1.7.0`
- `util-deprecate@1.0.2`
- `vfile-location@5.0.3`
- `vfile-message@4.0.3`
- `vfile@6.0.3`
- `web-namespaces@2.0.1`
- `xmlbuilder@10.1.1`
- `zwitch@2.0.4`

### MIT AND ISC AND BSD-3-Clause

- `victory-vendor@37.4.1`

### Unlicense

- `robust-predicates@3.0.3`
