# LiteLLM dependency inventory

[Flit third-party licenses](../THIRD_PARTY_LICENSES.md) describes scope and limitations.

## Python lockfile

All entries in LiteLLM's `uv.lock` are listed, including development groups,
optional extras and alternatives for different environments. The Dockerfile
selects Python 3.13, the admin-mcp group and the proxy, proxy-runtime,
extra-proxy, semantic-router, saml and bedrock-realtime extras.
A lockfile entry alone does not establish inclusion in the release.

| Package | Version or constraint | Source | License metadata |
| --- | --- | --- | --- |
| [a2a-sdk](https://pypi.org/project/a2a-sdk/1.1.0/) | `1.1.0` | uv.lock | Apache-2.0 |
| [aiodynamo](https://pypi.org/project/aiodynamo/24.7/) | `24.7` | uv.lock | Apache-2.0 |
| [aiofiles](https://pypi.org/project/aiofiles/24.1.0/) | `24.1.0` | uv.lock | Apache-2.0 |
| [aiohappyeyeballs](https://pypi.org/project/aiohappyeyeballs/2.6.1/) | `2.6.1` | uv.lock | PSF-2.0 |
| [aiohttp](https://pypi.org/project/aiohttp/3.14.5/) | `3.14.5` | uv.lock | Apache-2.0 AND MIT |
| [aiologic](https://pypi.org/project/aiologic/0.17.0/) | `0.17.0` | uv.lock | ISC License (ISCL) |
| [aiosignal](https://pypi.org/project/aiosignal/1.4.0/) | `1.4.0` | uv.lock | Apache 2.0 |
| [alabaster](https://pypi.org/project/alabaster/1.0.0/) | `1.0.0` | uv.lock | BSD License |
| [alembic](https://pypi.org/project/alembic/1.18.4/) | `1.18.4` | uv.lock | MIT |
| [annotated-doc](https://pypi.org/project/annotated-doc/0.0.4/) | `0.0.4` | uv.lock | MIT |
| [annotated-types](https://pypi.org/project/annotated-types/0.7.0/) | `0.7.0` | uv.lock | MIT License |
| [anthropic](https://pypi.org/project/anthropic/0.84.0/) | `0.84.0` | uv.lock | MIT |
| [anyio](https://pypi.org/project/anyio/4.14.2/) | `4.14.2` | uv.lock | MIT |
| [apscheduler](https://pypi.org/project/apscheduler/3.11.2/) | `3.11.2` | uv.lock | MIT |
| [argon2-cffi](https://pypi.org/project/argon2-cffi/25.1.0/) | `25.1.0` | uv.lock | MIT |
| [argon2-cffi-bindings](https://pypi.org/project/argon2-cffi-bindings/25.1.0/) | `25.1.0` | uv.lock | MIT |
| [asgiref](https://pypi.org/project/asgiref/3.11.1/) | `3.11.1` | uv.lock | BSD-3-Clause |
| [assemblyai](https://pypi.org/project/assemblyai/0.52.4/) | `0.52.4` | uv.lock | MIT |
| [astroid](https://pypi.org/project/astroid/4.0.4/) | `4.0.4` | uv.lock | LGPL-2.1-or-later |
| [async-timeout](https://pypi.org/project/async-timeout/5.0.1/) | `5.0.1` | uv.lock | Apache 2 |
| [attrs](https://pypi.org/project/attrs/26.1.0/) | `26.1.0` | uv.lock | MIT |
| [audioop-lts](https://pypi.org/project/audioop-lts/0.2.2/) | `0.2.2` | uv.lock | PSF-2.0 |
| [audioread](https://pypi.org/project/audioread/3.1.0/) | `3.1.0` | uv.lock | MIT |
| [aurelio-sdk](https://pypi.org/project/aurelio-sdk/0.0.19/) | `0.0.19` | uv.lock | MIT |
| [aws-sdk-bedrock-runtime](https://pypi.org/project/aws-sdk-bedrock-runtime/0.11.0/) | `0.11.0` | uv.lock | Apache-2.0 |
| [aws-sdk-signers](https://pypi.org/project/aws-sdk-signers/0.3.0/) | `0.3.0` | uv.lock | Apache License 2.0 |
| [awscrt](https://pypi.org/project/awscrt/0.32.2/) | `0.32.2` | uv.lock | Apache-2.0 |
| [azure-ai-contentsafety](https://pypi.org/project/azure-ai-contentsafety/1.0.0/) | `1.0.0` | uv.lock | MIT |
| [azure-core](https://pypi.org/project/azure-core/1.41.0/) | `1.41.0` | uv.lock | MIT |
| [azure-identity](https://pypi.org/project/azure-identity/1.25.2/) | `1.25.2` | uv.lock | MIT |
| [azure-keyvault-secrets](https://pypi.org/project/azure-keyvault-secrets/4.10.0/) | `4.10.0` | uv.lock | MIT |
| [azure-storage-blob](https://pypi.org/project/azure-storage-blob/12.28.0/) | `12.28.0` | uv.lock | MIT |
| [azure-storage-file-datalake](https://pypi.org/project/azure-storage-file-datalake/12.20.0/) | `12.20.0` | uv.lock | MIT |
| [babel](https://pypi.org/project/babel/2.18.0/) | `2.18.0` | uv.lock | BSD-3-Clause |
| [backoff](https://pypi.org/project/backoff/2.2.1/) | `2.2.1` | uv.lock | MIT |
| [backports-asyncio-runner](https://pypi.org/project/backports-asyncio-runner/1.2.0/) | `1.2.0` | uv.lock | PSF-2.0 |
| [backports-tarfile](https://pypi.org/project/backports-tarfile/1.2.0/) | `1.2.0` | uv.lock | MIT License |
| [basedpyright](https://pypi.org/project/basedpyright/1.39.7/) | `1.39.7` | uv.lock | MIT License |
| [beautifulsoup4](https://pypi.org/project/beautifulsoup4/4.14.3/) | `4.14.3` | uv.lock | MIT |
| [bidict](https://pypi.org/project/bidict/0.23.1/) | `0.23.1` | uv.lock | MPL 2.0 |
| [blinker](https://pypi.org/project/blinker/1.9.0/) | `1.9.0` | uv.lock | MIT License |
| [blockbuster](https://pypi.org/project/blockbuster/1.5.26/) | `1.5.26` | uv.lock | Apache Software License |
| [boto3](https://pypi.org/project/boto3/1.43.117/) | `1.43.117` | uv.lock | Apache-2.0 |
| [botocore](https://pypi.org/project/botocore/1.43.117/) | `1.43.117` | uv.lock | Apache-2.0 |
| [botocore-stubs](https://pypi.org/project/botocore-stubs/1.43.14/) | `1.43.14` | uv.lock | MIT |
| [brotli](https://pypi.org/project/brotli/1.2.1/) | `1.2.1` | uv.lock | MIT |
| [bytecode](https://pypi.org/project/bytecode/0.17.0/) | `0.17.0` | uv.lock | MIT |
| [cachetools](https://pypi.org/project/cachetools/7.1.1/) | `7.1.1` | uv.lock | MIT |
| [certifi](https://pypi.org/project/certifi/2026.10.19/) | `2026.10.19` | uv.lock | MPL-2.0 |
| [cffi](https://pypi.org/project/cffi/2.0.0/) | `2.0.0` | uv.lock | MIT |
| [chardet](https://pypi.org/project/chardet/7.4.3/) | `7.4.3` | uv.lock | 0BSD |
| [charset-normalizer](https://pypi.org/project/charset-normalizer/3.4.7/) | `3.4.7` | uv.lock | MIT |
| [chevron](https://pypi.org/project/chevron/0.14.0/) | `0.14.0` | uv.lock | MIT |
| [claude-agent-sdk](https://pypi.org/project/claude-agent-sdk/0.2.165/) | `0.2.165` | uv.lock | MIT |
| [click](https://pypi.org/project/click/8.5.0/) | `8.5.0` | uv.lock | BSD-3-Clause |
| [cloudpickle](https://pypi.org/project/cloudpickle/3.1.2/) | `3.1.2` | uv.lock | BSD-3-Clause |
| [colorama](https://pypi.org/project/colorama/0.4.6/) | `0.4.6` | uv.lock | BSD License |
| [coloredlogs](https://pypi.org/project/coloredlogs/15.0.1/) | `15.0.1` | uv.lock | MIT |
| [colorlog](https://pypi.org/project/colorlog/6.10.1/) | `6.10.1` | uv.lock | MIT |
| [configargparse](https://pypi.org/project/configargparse/1.7.5/) | `1.7.5` | uv.lock | MIT |
| [contourpy](https://pypi.org/project/contourpy/1.3.2/) | `1.3.2` | uv.lock | BSD-3-Clause |
| [contourpy](https://pypi.org/project/contourpy/1.3.3/) | `1.3.3` | uv.lock | BSD-3-Clause |
| [coverage](https://pypi.org/project/coverage/7.14.0/) | `7.14.0` | uv.lock | Apache-2.0 |
| [croniter](https://pypi.org/project/croniter/6.2.2/) | `6.2.2` | uv.lock | MIT |
| [cryptography](https://pypi.org/project/cryptography/50.0.0/) | `50.0.0` | uv.lock | Apache-2.0 OR BSD-3-Clause |
| [culsans](https://pypi.org/project/culsans/0.11.0/) | `0.11.0` | uv.lock | ISC License (ISCL) |
| [cycler](https://pypi.org/project/cycler/0.12.1/) | `0.12.1` | uv.lock | BSD License |
| [databricks-sdk](https://pypi.org/project/databricks-sdk/0.108.0/) | `0.108.0` | uv.lock | Apache Software License |
| [dataclasses-json](https://pypi.org/project/dataclasses-json/0.6.7/) | `0.6.7` | uv.lock | MIT |
| [ddtrace](https://pypi.org/project/ddtrace/4.11.0/) | `4.11.0` | uv.lock | LICENSE.BSD3 |
| [deprecated](https://pypi.org/project/deprecated/1.3.1/) | `1.3.1` | uv.lock | MIT |
| [detect-secrets](https://pypi.org/project/detect-secrets/1.5.0/) | `1.5.0` | uv.lock | Apache Software License |
| [diff-cover](https://pypi.org/project/diff-cover/9.7.2/) | `9.7.2` | uv.lock | Apache-2.0 |
| [dill](https://pypi.org/project/dill/0.4.1/) | `0.4.1` | uv.lock | BSD-3-Clause |
| [diskcache](https://pypi.org/project/diskcache/5.6.3/) | `5.6.3` | uv.lock | Apache 2.0 |
| [distro](https://pypi.org/project/distro/1.9.0/) | `1.9.0` | uv.lock | Apache License, Version 2.0 |
| [dnspython](https://pypi.org/project/dnspython/2.8.0/) | `2.8.0` | uv.lock | ISC |
| [docker](https://pypi.org/project/docker/7.1.0/) | `7.1.0` | uv.lock | Apache Software License |
| [docstring-parser](https://pypi.org/project/docstring-parser/0.18.0/) | `0.18.0` | uv.lock | MIT |
| [docutils](https://pypi.org/project/docutils/0.21.2/) | `0.21.2` | uv.lock | BSD License, GNU General Public License (GPL), Python Software Foundation License, Public Domain |
| [docutils](https://pypi.org/project/docutils/0.22.4/) | `0.22.4` | uv.lock | BSD License, GNU General Public License (GPL), Public Domain |
| [email-validator](https://pypi.org/project/email-validator/2.3.0/) | `2.3.0` | uv.lock | Unlicense |
| [envier](https://pypi.org/project/envier/0.6.1/) | `0.6.1` | uv.lock | MIT |
| [exceptiongroup](https://pypi.org/project/exceptiongroup/1.3.1/) | `1.3.1` | uv.lock | MIT License |
| [execnet](https://pypi.org/project/execnet/2.1.2/) | `2.1.2` | uv.lock | MIT |
| [executing](https://pypi.org/project/executing/2.2.1/) | `2.2.1` | uv.lock | MIT |
| [expression](https://pypi.org/project/expression/5.6.0/) | `5.6.0` | uv.lock | MIT |
| [fakeredis](https://pypi.org/project/fakeredis/2.34.1/) | `2.34.1` | uv.lock | BSD-3-Clause |
| [fastapi](https://pypi.org/project/fastapi/0.136.3/) | `0.136.3` | uv.lock | MIT |
| [fastapi-offline](https://pypi.org/project/fastapi-offline/1.7.6/) | `1.7.6` | uv.lock | MIT |
| [fastapi-sso](https://pypi.org/project/fastapi-sso/0.19.0/) | `0.19.0` | uv.lock | MIT |
| [fastuuid](https://pypi.org/project/fastuuid/0.14.0/) | `0.14.0` | uv.lock | BSD License |
| [filelock](https://pypi.org/project/filelock/3.32.7/) | `3.32.7` | uv.lock | MIT |
| [flask](https://pypi.org/project/flask/3.1.3/) | `3.1.3` | uv.lock | BSD-3-Clause |
| [flask-cors](https://pypi.org/project/flask-cors/6.0.2/) | `6.0.2` | uv.lock | MIT |
| [flask-login](https://pypi.org/project/flask-login/0.6.3/) | `0.6.3` | uv.lock | MIT |
| [fonttools](https://pypi.org/project/fonttools/4.62.1/) | `4.62.1` | uv.lock | MIT |
| [forbiddenfruit](https://pypi.org/project/forbiddenfruit/0.1.4/) | `0.1.4` | uv.lock | GNU General Public License v3 or later (GPLv3+), MIT License |
| [frozenlist](https://pypi.org/project/frozenlist/1.8.0/) | `1.8.0` | uv.lock | Apache-2.0 |
| [fsspec](https://pypi.org/project/fsspec/2026.7.0/) | `2026.7.0` | uv.lock | BSD-3-Clause |
| [gevent](https://pypi.org/project/gevent/25.9.1/) | `25.9.1` | uv.lock | MIT |
| [geventhttpclient](https://pypi.org/project/geventhttpclient/2.3.9/) | `2.3.9` | uv.lock | MIT |
| [gitdb](https://pypi.org/project/gitdb/4.0.12/) | `4.0.12` | uv.lock | BSD License |
| [gitpython](https://pypi.org/project/gitpython/3.2.1/) | `3.2.1` | uv.lock | BSD-3-Clause |
| [google-ai-generativelanguage](https://pypi.org/project/google-ai-generativelanguage/0.6.15/) | `0.6.15` | uv.lock | Apache 2.0 |
| [google-api-core](https://pypi.org/project/google-api-core/2.25.2/) | `2.25.2` | uv.lock | Apache 2.0 |
| [google-api-core](https://pypi.org/project/google-api-core/2.30.3/) | `2.30.3` | uv.lock | Apache 2.0 |
| [google-api-python-client](https://pypi.org/project/google-api-python-client/2.196.0/) | `2.196.0` | uv.lock | Apache 2.0 |
| [google-auth](https://pypi.org/project/google-auth/2.52.0/) | `2.52.0` | uv.lock | Apache 2.0 |
| [google-auth-httplib2](https://pypi.org/project/google-auth-httplib2/0.4.0/) | `0.4.0` | uv.lock | Apache 2.0 |
| [google-cloud-aiplatform](https://pypi.org/project/google-cloud-aiplatform/1.133.0/) | `1.133.0` | uv.lock | Apache 2.0 |
| [google-cloud-bigquery](https://pypi.org/project/google-cloud-bigquery/3.30.0/) | `3.30.0` | uv.lock | Apache 2.0 |
| [google-cloud-core](https://pypi.org/project/google-cloud-core/2.6.0/) | `2.6.0` | uv.lock | Apache 2.0 |
| [google-cloud-iam](https://pypi.org/project/google-cloud-iam/2.19.1/) | `2.19.1` | uv.lock | Apache 2.0 |
| [google-cloud-kms](https://pypi.org/project/google-cloud-kms/2.24.2/) | `2.24.2` | uv.lock | Apache 2.0 |
| [google-cloud-resource-manager](https://pypi.org/project/google-cloud-resource-manager/1.17.0/) | `1.17.0` | uv.lock | Apache 2.0 |
| [google-cloud-speech](https://pypi.org/project/google-cloud-speech/2.40.0/) | `2.40.0` | uv.lock | Apache-2.0 |
| [google-cloud-storage](https://pypi.org/project/google-cloud-storage/3.4.1/) | `3.4.1` | uv.lock | Apache 2.0 |
| [google-cloud-storage](https://pypi.org/project/google-cloud-storage/3.10.1/) | `3.10.1` | uv.lock | Apache 2.0 |
| [google-crc32c](https://pypi.org/project/google-crc32c/1.8.0/) | `1.8.0` | uv.lock | Apache-2.0 |
| [google-genai](https://pypi.org/project/google-genai/1.37.0/) | `1.37.0` | uv.lock | Apache-2.0 |
| [google-generativeai](https://pypi.org/project/google-generativeai/0.8.6/) | `0.8.6` | uv.lock | Apache 2.0 |
| [google-resumable-media](https://pypi.org/project/google-resumable-media/2.9.0/) | `2.9.0` | uv.lock | Apache 2.0 |
| [googleapis-common-protos](https://pypi.org/project/googleapis-common-protos/1.75.0/) | `1.75.0` | uv.lock | Apache 2.0 |
| [granian](https://pypi.org/project/granian/2.7.4/) | `2.7.4` | uv.lock | BSD-3-Clause |
| [graphene](https://pypi.org/project/graphene/3.4.3/) | `3.4.3` | uv.lock | MIT |
| [graphql-core](https://pypi.org/project/graphql-core/3.2.12/) | `3.2.12` | uv.lock | MIT license |
| [graphql-relay](https://pypi.org/project/graphql-relay/3.2.0/) | `3.2.0` | uv.lock | MIT |
| [greenlet](https://pypi.org/project/greenlet/3.5.0/) | `3.5.0` | uv.lock | MIT AND PSF-2.0 |
| [grpc-google-iam-v1](https://pypi.org/project/grpc-google-iam-v1/0.14.4/) | `0.14.4` | uv.lock | Apache 2.0 |
| [grpcio](https://pypi.org/project/grpcio/1.84.1/) | `1.84.1` | uv.lock | Apache-2.0 |
| [grpcio-status](https://pypi.org/project/grpcio-status/1.71.2/) | `1.71.2` | uv.lock | Apache License 2.0 |
| [grpcio-tools](https://pypi.org/project/grpcio-tools/1.71.2/) | `1.71.2` | uv.lock | Apache License 2.0 |
| [gunicorn](https://pypi.org/project/gunicorn/23.0.0/) | `23.0.0` | uv.lock | MIT |
| [h11](https://pypi.org/project/h11/0.16.0/) | `0.16.0` | uv.lock | MIT |
| [h2](https://pypi.org/project/h2/4.4.1/) | `4.4.1` | uv.lock | MIT |
| [hf-xet](https://pypi.org/project/hf-xet/1.6.0/) | `1.6.0` | uv.lock | Apache-2.0 |
| [hiredis](https://pypi.org/project/hiredis/3.4.0/) | `3.4.0` | uv.lock | MIT |
| [hpack](https://pypi.org/project/hpack/4.2.0/) | `4.2.0` | uv.lock | MIT |
| [httpcore](https://pypi.org/project/httpcore/1.0.9/) | `1.0.9` | uv.lock | BSD-3-Clause |
| [httpcore2](https://pypi.org/project/httpcore2/2.13.0/) | `2.13.0` | uv.lock | BSD-3-Clause |
| [httplib2](https://pypi.org/project/httplib2/0.32.0/) | `0.32.0` | uv.lock | MIT |
| [httpx](https://pypi.org/project/httpx/0.28.1/) | `0.28.1` | uv.lock | BSD-3-Clause |
| [httpx-sse](https://pypi.org/project/httpx-sse/0.4.3/) | `0.4.3` | uv.lock | MIT |
| [httpx2](https://pypi.org/project/httpx2/2.13.0/) | `2.13.0` | uv.lock | BSD-3-Clause |
| [httpx2-jsfetch](https://pypi.org/project/httpx2-jsfetch/1.0/) | `1.0` | uv.lock | BSD-3-Clause |
| [huey](https://pypi.org/project/huey/2.6.0/) | `2.6.0` | uv.lock | MIT |
| [huggingface-hub](https://pypi.org/project/huggingface-hub/1.32.0/) | `1.32.0` | uv.lock | Apache-2.0 |
| [humanfriendly](https://pypi.org/project/humanfriendly/10.0/) | `10.0` | uv.lock | MIT |
| [hypercorn](https://pypi.org/project/hypercorn/0.17.3/) | `0.17.3` | uv.lock | MIT |
| [hyperframe](https://pypi.org/project/hyperframe/6.1.0/) | `6.1.0` | uv.lock | MIT |
| [hypothesis](https://pypi.org/project/hypothesis/6.165.10/) | `6.165.10` | uv.lock | MPL-2.0 |
| [idna](https://pypi.org/project/idna/3.19/) | `3.19` | uv.lock | BSD-3-Clause |
| [ijson](https://pypi.org/project/ijson/3.5.1/) | `3.5.1` | uv.lock | BSD-3-Clause AND ISC |
| [imagesize](https://pypi.org/project/imagesize/2.0.0/) | `2.0.0` | uv.lock | MIT |
| [importlib-metadata](https://pypi.org/project/importlib-metadata/8.5.0/) | `8.5.0` | uv.lock | Apache Software License |
| [inflection](https://pypi.org/project/inflection/0.5.1/) | `0.5.1` | uv.lock | MIT |
| [iniconfig](https://pypi.org/project/iniconfig/2.3.0/) | `2.3.0` | uv.lock | MIT |
| [inquirerpy](https://pypi.org/project/inquirerpy/0.3.4/) | `0.3.4` | uv.lock | MIT |
| [isodate](https://pypi.org/project/isodate/0.7.2/) | `0.7.2` | uv.lock | BSD License |
| [isort](https://pypi.org/project/isort/8.0.1/) | `8.0.1` | uv.lock | MIT |
| [itsdangerous](https://pypi.org/project/itsdangerous/2.2.0/) | `2.2.0` | uv.lock | BSD License |
| [jaraco-classes](https://pypi.org/project/jaraco-classes/3.4.0/) | `3.4.0` | uv.lock | MIT License |
| [jaraco-context](https://pypi.org/project/jaraco-context/6.1.2/) | `6.1.2` | uv.lock | MIT |
| [jaraco-functools](https://pypi.org/project/jaraco-functools/4.6.0/) | `4.6.0` | uv.lock | MIT |
| [jeepney](https://pypi.org/project/jeepney/0.9.0/) | `0.9.0` | uv.lock | MIT |
| [jinja2](https://pypi.org/project/jinja2/3.1.6/) | `3.1.6` | uv.lock | BSD License |
| [jiter](https://pypi.org/project/jiter/0.14.0/) | `0.14.0` | uv.lock | MIT |
| [jmespath](https://pypi.org/project/jmespath/1.1.0/) | `1.1.0` | uv.lock | MIT |
| [joblib](https://pypi.org/project/joblib/1.5.3/) | `1.5.3` | uv.lock | BSD-3-Clause |
| [json-rpc](https://pypi.org/project/json-rpc/1.15.0/) | `1.15.0` | uv.lock | MIT |
| [jsonlines](https://pypi.org/project/jsonlines/4.0.0/) | `4.0.0` | uv.lock | BSD |
| [jsonpatch](https://pypi.org/project/jsonpatch/1.33/) | `1.33` | uv.lock | Modified BSD License |
| [jsonpickle](https://pypi.org/project/jsonpickle/3.4.2/) | `3.4.2` | uv.lock | BSD License |
| [jsonpointer](https://pypi.org/project/jsonpointer/3.1.1/) | `3.1.1` | uv.lock | Modified BSD License |
| [jsonschema](https://pypi.org/project/jsonschema/4.26.0/) | `4.26.0` | uv.lock | MIT |
| [jsonschema-path](https://pypi.org/project/jsonschema-path/0.3.4/) | `0.3.4` | uv.lock | Apache-2.0 |
| [jsonschema-specifications](https://pypi.org/project/jsonschema-specifications/2025.9.1/) | `2025.9.1` | uv.lock | MIT |
| [keyring](https://pypi.org/project/keyring/25.7.0/) | `25.7.0` | uv.lock | MIT |
| [kiwisolver](https://pypi.org/project/kiwisolver/1.5.0/) | `1.5.0` | uv.lock | BSD License |
| [langchain](https://pypi.org/project/langchain/1.3.9/) | `1.3.9` | uv.lock | MIT |
| [langchain-classic](https://pypi.org/project/langchain-classic/1.0.7/) | `1.0.7` | uv.lock | MIT |
| [langchain-community](https://pypi.org/project/langchain-community/0.3.31/) | `0.3.31` | uv.lock | MIT |
| [langchain-community](https://pypi.org/project/langchain-community/0.4.1/) | `0.4.1` | uv.lock | MIT |
| [langchain-core](https://pypi.org/project/langchain-core/1.4.8/) | `1.4.8` | uv.lock | MIT |
| [langchain-openai](https://pypi.org/project/langchain-openai/1.1.14/) | `1.1.14` | uv.lock | MIT |
| [langchain-protocol](https://pypi.org/project/langchain-protocol/0.0.18/) | `0.0.18` | uv.lock | MIT |
| [langchain-text-splitters](https://pypi.org/project/langchain-text-splitters/1.1.2/) | `1.1.2` | uv.lock | MIT |
| [langfuse](https://pypi.org/project/langfuse/4.15.2/) | `4.15.2` | uv.lock | MIT |
| [langgraph](https://pypi.org/project/langgraph/1.2.6/) | `1.2.6` | uv.lock | MIT |
| [langgraph-checkpoint](https://pypi.org/project/langgraph-checkpoint/4.1.1/) | `4.1.1` | uv.lock | MIT |
| [langgraph-prebuilt](https://pypi.org/project/langgraph-prebuilt/1.1.0/) | `1.1.0` | uv.lock | MIT |
| [langgraph-sdk](https://pypi.org/project/langgraph-sdk/0.4.4/) | `0.4.4` | uv.lock | MIT |
| [langsmith](https://pypi.org/project/langsmith/0.8.18/) | `0.8.18` | uv.lock | MIT |
| [lazy-object-proxy](https://pypi.org/project/lazy-object-proxy/1.12.0/) | `1.12.0` | uv.lock | BSD-2-Clause |
| [librt](https://pypi.org/project/librt/0.15.0/) | `0.15.0` | uv.lock | MIT |
| litellm | `1.106.4` | uv.lock | MIT (outside enterprise/) |
| litellm-admin-mcp | `0.1.0` | uv.lock | MIT |
| litellm-proxy-extras | `0.4.108` | uv.lock | MIT |
| [llm-sandbox](https://pypi.org/project/llm-sandbox/0.3.39/) | `0.3.39` | uv.lock | MIT |
| [locust](https://pypi.org/project/locust/2.45.0/) | `2.45.0` | uv.lock | MIT |
| [logfire](https://pypi.org/project/logfire/5.2.0/) | `5.2.0` | uv.lock | MIT |
| [lunary](https://pypi.org/project/lunary/1.4.36/) | `1.4.36` | uv.lock | Review upstream license |
| [lunary](https://pypi.org/project/lunary/1.4.37/) | `1.4.37` | uv.lock | Review upstream license |
| [lxml](https://pypi.org/project/lxml/6.1.1/) | `6.1.1` | uv.lock | BSD-3-Clause |
| [mako](https://pypi.org/project/mako/1.4.2/) | `1.4.2` | uv.lock | MIT |
| [mangum](https://pypi.org/project/mangum/0.17.0/) | `0.17.0` | uv.lock | MIT |
| [markdown-it-py](https://pypi.org/project/markdown-it-py/4.2.0/) | `4.2.0` | uv.lock | MIT License |
| [markupsafe](https://pypi.org/project/markupsafe/3.0.3/) | `3.0.3` | uv.lock | BSD-3-Clause |
| [marshmallow](https://pypi.org/project/marshmallow/3.26.2/) | `3.26.2` | uv.lock | MIT License |
| [matplotlib](https://pypi.org/project/matplotlib/3.10.9/) | `3.10.9` | uv.lock | Python Software Foundation License |
| [mccabe](https://pypi.org/project/mccabe/0.7.0/) | `0.7.0` | uv.lock | Expat license |
| [mcp](https://pypi.org/project/mcp/2.2.0/) | `2.2.0` | uv.lock | MIT |
| [mcp-types](https://pypi.org/project/mcp-types/2.2.0/) | `2.2.0` | uv.lock | MIT |
| [mdurl](https://pypi.org/project/mdurl/0.1.2/) | `0.1.2` | uv.lock | MIT License |
| [ml-dtypes](https://pypi.org/project/ml-dtypes/0.4.1/) | `0.4.1` | uv.lock | Apache-2.0 |
| [mlflow](https://pypi.org/project/mlflow/3.17.2/) | `3.17.2` | uv.lock | Apache Software License |
| [mlflow-skinny](https://pypi.org/project/mlflow-skinny/3.17.2/) | `3.17.2` | uv.lock | Apache Software License |
| [mlflow-tracing](https://pypi.org/project/mlflow-tracing/3.17.2/) | `3.17.2` | uv.lock | Apache Software License |
| [monotonic](https://pypi.org/project/monotonic/1.6/) | `1.6` | uv.lock | Apache |
| [more-itertools](https://pypi.org/project/more-itertools/11.0.2/) | `11.0.2` | uv.lock | MIT |
| [msal](https://pypi.org/project/msal/1.37.0/) | `1.37.0` | uv.lock | MIT |
| [msal-extensions](https://pypi.org/project/msal-extensions/1.3.1/) | `1.3.1` | uv.lock | MIT |
| [msgpack](https://pypi.org/project/msgpack/1.2.1/) | `1.2.1` | uv.lock | Apache-2.0 |
| [multidict](https://pypi.org/project/multidict/6.9.1/) | `6.9.1` | uv.lock | Apache License 2.0 |
| [mypy](https://pypi.org/project/mypy/1.20.1/) | `1.20.1` | uv.lock | MIT |
| [mypy-extensions](https://pypi.org/project/mypy-extensions/1.1.0/) | `1.1.0` | uv.lock | MIT |
| [nodeenv](https://pypi.org/project/nodeenv/1.10.0/) | `1.10.0` | uv.lock | BSD |
| [nodejs-wheel-binaries](https://pypi.org/project/nodejs-wheel-binaries/24.16.0/) | `24.16.0` | uv.lock | MIT License |
| [numpy](https://pypi.org/project/numpy/1.26.4/) | `1.26.4` | uv.lock | BSD-3-Clause + bundled notices |
| [numpy](https://pypi.org/project/numpy/2.4.4/) | `2.4.4` | uv.lock | BSD-3-Clause + bundled notices |
| [numpydoc](https://pypi.org/project/numpydoc/1.8.0/) | `1.8.0` | uv.lock | BSD License |
| [nvidia-riva-client](https://pypi.org/project/nvidia-riva-client/2.16.0/) | `2.16.0` | uv.lock | MIT |
| [oauthlib](https://pypi.org/project/oauthlib/4.0.0/) | `4.0.0` | uv.lock | BSD-3-Clause |
| [openai](https://pypi.org/project/openai/2.33.0/) | `2.33.0` | uv.lock | Apache-2.0 |
| [openapi-core](https://pypi.org/project/openapi-core/0.22.0/) | `0.22.0` | uv.lock | BSD-3-Clause |
| [openapi-schema-validator](https://pypi.org/project/openapi-schema-validator/0.6.3/) | `0.6.3` | uv.lock | BSD-3-Clause |
| [openapi-spec-validator](https://pypi.org/project/openapi-spec-validator/0.7.2/) | `0.7.2` | uv.lock | Apache-2.0 |
| [opentelemetry-api](https://pypi.org/project/opentelemetry-api/1.45.1/) | `1.45.1` | uv.lock | Apache-2.0 |
| [opentelemetry-exporter-http-transport](https://pypi.org/project/opentelemetry-exporter-http-transport/0.66b1/) | `0.66b1` | uv.lock | Apache-2.0 |
| [opentelemetry-exporter-otlp](https://pypi.org/project/opentelemetry-exporter-otlp/1.45.1/) | `1.45.1` | uv.lock | Apache-2.0 |
| [opentelemetry-exporter-otlp-common](https://pypi.org/project/opentelemetry-exporter-otlp-common/0.66b1/) | `0.66b1` | uv.lock | Apache-2.0 |
| [opentelemetry-exporter-otlp-proto-common](https://pypi.org/project/opentelemetry-exporter-otlp-proto-common/1.45.1/) | `1.45.1` | uv.lock | Apache-2.0 |
| [opentelemetry-exporter-otlp-proto-grpc](https://pypi.org/project/opentelemetry-exporter-otlp-proto-grpc/1.45.1/) | `1.45.1` | uv.lock | Apache-2.0 |
| [opentelemetry-exporter-otlp-proto-http](https://pypi.org/project/opentelemetry-exporter-otlp-proto-http/1.45.1/) | `1.45.1` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation](https://pypi.org/project/opentelemetry-instrumentation/0.66b1/) | `0.66b1` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-alephalpha](https://pypi.org/project/opentelemetry-instrumentation-alephalpha/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-anthropic](https://pypi.org/project/opentelemetry-instrumentation-anthropic/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-asgi](https://pypi.org/project/opentelemetry-instrumentation-asgi/0.66b1/) | `0.66b1` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-bedrock](https://pypi.org/project/opentelemetry-instrumentation-bedrock/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-chromadb](https://pypi.org/project/opentelemetry-instrumentation-chromadb/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-cohere](https://pypi.org/project/opentelemetry-instrumentation-cohere/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-fastapi](https://pypi.org/project/opentelemetry-instrumentation-fastapi/0.66b1/) | `0.66b1` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-google-generativeai](https://pypi.org/project/opentelemetry-instrumentation-google-generativeai/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-groq](https://pypi.org/project/opentelemetry-instrumentation-groq/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-haystack](https://pypi.org/project/opentelemetry-instrumentation-haystack/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-lancedb](https://pypi.org/project/opentelemetry-instrumentation-lancedb/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-langchain](https://pypi.org/project/opentelemetry-instrumentation-langchain/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-llamaindex](https://pypi.org/project/opentelemetry-instrumentation-llamaindex/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-logging](https://pypi.org/project/opentelemetry-instrumentation-logging/0.66b1/) | `0.66b1` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-marqo](https://pypi.org/project/opentelemetry-instrumentation-marqo/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-milvus](https://pypi.org/project/opentelemetry-instrumentation-milvus/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-mistralai](https://pypi.org/project/opentelemetry-instrumentation-mistralai/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-ollama](https://pypi.org/project/opentelemetry-instrumentation-ollama/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-openai](https://pypi.org/project/opentelemetry-instrumentation-openai/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-pinecone](https://pypi.org/project/opentelemetry-instrumentation-pinecone/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-qdrant](https://pypi.org/project/opentelemetry-instrumentation-qdrant/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-replicate](https://pypi.org/project/opentelemetry-instrumentation-replicate/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-requests](https://pypi.org/project/opentelemetry-instrumentation-requests/0.66b1/) | `0.66b1` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-sagemaker](https://pypi.org/project/opentelemetry-instrumentation-sagemaker/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-sqlalchemy](https://pypi.org/project/opentelemetry-instrumentation-sqlalchemy/0.66b1/) | `0.66b1` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-threading](https://pypi.org/project/opentelemetry-instrumentation-threading/0.66b1/) | `0.66b1` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-together](https://pypi.org/project/opentelemetry-instrumentation-together/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-transformers](https://pypi.org/project/opentelemetry-instrumentation-transformers/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-urllib3](https://pypi.org/project/opentelemetry-instrumentation-urllib3/0.66b1/) | `0.66b1` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-vertexai](https://pypi.org/project/opentelemetry-instrumentation-vertexai/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-watsonx](https://pypi.org/project/opentelemetry-instrumentation-watsonx/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-instrumentation-weaviate](https://pypi.org/project/opentelemetry-instrumentation-weaviate/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [opentelemetry-proto](https://pypi.org/project/opentelemetry-proto/1.45.1/) | `1.45.1` | uv.lock | Apache-2.0 |
| [opentelemetry-sdk](https://pypi.org/project/opentelemetry-sdk/1.45.1/) | `1.45.1` | uv.lock | Apache-2.0 |
| [opentelemetry-semantic-conventions](https://pypi.org/project/opentelemetry-semantic-conventions/0.66b1/) | `0.66b1` | uv.lock | Apache-2.0 |
| [opentelemetry-semantic-conventions-ai](https://pypi.org/project/opentelemetry-semantic-conventions-ai/0.4.2/) | `0.4.2` | uv.lock | Apache-2.0 |
| [opentelemetry-util-http](https://pypi.org/project/opentelemetry-util-http/0.66b1/) | `0.66b1` | uv.lock | Apache-2.0 |
| [orjson](https://pypi.org/project/orjson/3.11.6/) | `3.11.6` | uv.lock | MPL-2.0 AND (Apache-2.0 OR MIT) |
| [ormsgpack](https://pypi.org/project/ormsgpack/1.12.2/) | `1.12.2` | uv.lock | Apache-2.0 OR MIT |
| [packaging](https://pypi.org/project/packaging/26.2/) | `26.2` | uv.lock | Apache-2.0 OR BSD-2-Clause |
| [pandas](https://pypi.org/project/pandas/2.3.3/) | `2.3.3` | uv.lock | BSD-3-Clause |
| [parameterized](https://pypi.org/project/parameterized/0.9.0/) | `0.9.0` | uv.lock | FreeBSD |
| [pathable](https://pypi.org/project/pathable/0.4.4/) | `0.4.4` | uv.lock | Apache-2.0 |
| [pathspec](https://pypi.org/project/pathspec/1.1.1/) | `1.1.1` | uv.lock | Mozilla Public License 2.0 (MPL 2.0) |
| [pfzy](https://pypi.org/project/pfzy/0.3.4/) | `0.3.4` | uv.lock | MIT |
| [pillow](https://pypi.org/project/pillow/12.3.0/) | `12.3.0` | uv.lock | MIT-CMU |
| [pillow](https://pypi.org/project/pillow/13.0.0/) | `13.0.0` | uv.lock | MIT-CMU |
| [platformdirs](https://pypi.org/project/platformdirs/4.9.6/) | `4.9.6` | uv.lock | MIT |
| [playwright](https://pypi.org/project/playwright/1.61.0/) | `1.61.0` | uv.lock | Apache-2.0 |
| [pluggy](https://pypi.org/project/pluggy/1.6.0/) | `1.6.0` | uv.lock | MIT |
| [polars](https://pypi.org/project/polars/1.38.1/) | `1.38.1` | uv.lock | MIT License |
| [polars-runtime-32](https://pypi.org/project/polars-runtime-32/1.38.1/) | `1.38.1` | uv.lock | MIT License |
| [posthog](https://pypi.org/project/posthog/3.25.0/) | `3.25.0` | uv.lock | MIT |
| [prettytable](https://pypi.org/project/prettytable/3.17.0/) | `3.17.0` | uv.lock | BSD-3-Clause |
| [priority](https://pypi.org/project/priority/2.0.0/) | `2.0.0` | uv.lock | MIT |
| [prisma](https://pypi.org/project/prisma/0.11.0/) | `0.11.0` | uv.lock | APACHE |
| [prometheus-client](https://pypi.org/project/prometheus-client/0.20.0/) | `0.20.0` | uv.lock | Apache Software License 2.0 |
| [prompt-toolkit](https://pypi.org/project/prompt-toolkit/3.0.52/) | `3.0.52` | uv.lock | BSD License |
| [propcache](https://pypi.org/project/propcache/0.5.2/) | `0.5.2` | uv.lock | Apache-2.0 |
| [proto-plus](https://pypi.org/project/proto-plus/1.28.0/) | `1.28.0` | uv.lock | Apache 2.0 |
| [protobuf](https://pypi.org/project/protobuf/5.29.6/) | `5.29.6` | uv.lock | 3-Clause BSD License |
| [psutil](https://pypi.org/project/psutil/7.2.2/) | `7.2.2` | uv.lock | BSD-3-Clause |
| [psycopg](https://pypi.org/project/psycopg/3.3.3/) | `3.3.3` | uv.lock | LGPL-3.0-only |
| [psycopg-binary](https://pypi.org/project/psycopg-binary/3.3.3/) | `3.3.3` | uv.lock | LGPL-3.0-only |
| [psycopg2-binary](https://pypi.org/project/psycopg2-binary/2.9.11/) | `2.9.11` | uv.lock | LGPL with exceptions |
| [pyarrow](https://pypi.org/project/pyarrow/23.0.1/) | `23.0.1` | uv.lock | Apache-2.0 |
| [pyasn1](https://pypi.org/project/pyasn1/0.6.4/) | `0.6.4` | uv.lock | BSD-2-Clause |
| [pyasn1-modules](https://pypi.org/project/pyasn1-modules/0.4.2/) | `0.4.2` | uv.lock | BSD |
| [pycparser](https://pypi.org/project/pycparser/3.0/) | `3.0` | uv.lock | BSD-3-Clause |
| [pydantic](https://pypi.org/project/pydantic/2.13.4/) | `2.13.4` | uv.lock | MIT |
| [pydantic-core](https://pypi.org/project/pydantic-core/2.46.4/) | `2.46.4` | uv.lock | MIT |
| [pydantic-settings](https://pypi.org/project/pydantic-settings/2.14.2/) | `2.14.2` | uv.lock | MIT |
| [pyee](https://pypi.org/project/pyee/13.0.1/) | `13.0.1` | uv.lock | MIT |
| [pygithub](https://pypi.org/project/pygithub/2.8.1/) | `2.8.1` | uv.lock | GNU Library or Lesser General Public License (LGPL) |
| [pygments](https://pypi.org/project/pygments/2.20.0/) | `2.20.0` | uv.lock | BSD-2-Clause |
| [pyhumps](https://pypi.org/project/pyhumps/3.8.0/) | `3.8.0` | uv.lock | The Unlicense (Unlicense) |
| [pyjwt](https://pypi.org/project/pyjwt/2.15.0/) | `2.15.0` | uv.lock | MIT |
| [pylint](https://pypi.org/project/pylint/4.0.5/) | `4.0.5` | uv.lock | GPL-2.0-or-later |
| [pynacl](https://pypi.org/project/pynacl/1.6.2/) | `1.6.2` | uv.lock | Apache-2.0 |
| [pyparsing](https://pypi.org/project/pyparsing/3.3.2/) | `3.3.2` | uv.lock | MIT |
| [pypdf](https://pypi.org/project/pypdf/6.21.2/) | `6.21.2` | uv.lock | BSD-3-Clause |
| [pyreadline3](https://pypi.org/project/pyreadline3/3.5.4/) | `3.5.4` | uv.lock | BSD |
| [pyroscope-io](https://pypi.org/project/pyroscope-io/0.8.16/) | `0.8.16` | uv.lock | Apache 2.0 |
| [pytest](https://pypi.org/project/pytest/9.0.3/) | `9.0.3` | uv.lock | MIT |
| [pytest-asyncio](https://pypi.org/project/pytest-asyncio/1.3.0/) | `1.3.0` | uv.lock | Apache-2.0 |
| [pytest-codspeed](https://pypi.org/project/pytest-codspeed/4.3.0/) | `4.3.0` | uv.lock | MIT |
| [pytest-cov](https://pypi.org/project/pytest-cov/5.0.0/) | `5.0.0` | uv.lock | MIT |
| [pytest-mock](https://pypi.org/project/pytest-mock/3.15.1/) | `3.15.1` | uv.lock | MIT |
| [pytest-recording](https://pypi.org/project/pytest-recording/0.13.4/) | `0.13.4` | uv.lock | MIT |
| [pytest-rerunfailures](https://pypi.org/project/pytest-rerunfailures/15.1/) | `15.1` | uv.lock | MPL-2.0 |
| [pytest-retry](https://pypi.org/project/pytest-retry/1.7.0/) | `1.7.0` | uv.lock | MIT |
| [pytest-socket](https://pypi.org/project/pytest-socket/0.8.1/) | `0.8.1` | uv.lock | MIT |
| [pytest-timeout](https://pypi.org/project/pytest-timeout/2.4.0/) | `2.4.0` | uv.lock | MIT |
| [pytest-xdist](https://pypi.org/project/pytest-xdist/3.8.0/) | `3.8.0` | uv.lock | MIT |
| [python-dateutil](https://pypi.org/project/python-dateutil/2.9.0.post0/) | `2.9.0.post0` | uv.lock | Apache-2.0 OR BSD-3-Clause |
| [python-dotenv](https://pypi.org/project/python-dotenv/1.2.2/) | `1.2.2` | uv.lock | BSD-3-Clause |
| [python-engineio](https://pypi.org/project/python-engineio/4.13.3/) | `4.13.3` | uv.lock | MIT |
| [python-multipart](https://pypi.org/project/python-multipart/0.0.32/) | `0.0.32` | uv.lock | Apache-2.0 |
| [python-socketio](https://pypi.org/project/python-socketio/5.16.3/) | `5.16.3` | uv.lock | MIT |
| [python-ulid](https://pypi.org/project/python-ulid/3.1.0/) | `3.1.0` | uv.lock | MIT |
| [python3-saml](https://pypi.org/project/python3-saml/1.16.0/) | `1.16.0` | uv.lock | MIT |
| [pytz](https://pypi.org/project/pytz/2026.2/) | `2026.2` | uv.lock | MIT |
| [pywin32](https://pypi.org/project/pywin32/311/) | `311` | uv.lock | PSF |
| [pywin32-ctypes](https://pypi.org/project/pywin32-ctypes/0.2.3/) | `0.2.3` | uv.lock | BSD-3-Clause |
| [pyyaml](https://pypi.org/project/pyyaml/6.0.3/) | `6.0.3` | uv.lock | MIT |
| [pyzmq](https://pypi.org/project/pyzmq/27.1.0/) | `27.1.0` | uv.lock | BSD-3-Clause |
| [redis](https://pypi.org/project/redis/5.3.1/) | `5.3.1` | uv.lock | MIT |
| [redisvl](https://pypi.org/project/redisvl/0.4.1/) | `0.4.1` | uv.lock | MIT |
| [referencing](https://pypi.org/project/referencing/0.36.2/) | `0.36.2` | uv.lock | MIT |
| [regex](https://pypi.org/project/regex/2026.5.9/) | `2026.5.9` | uv.lock | Apache-2.0 AND CNRI-Python |
| [reportlab](https://pypi.org/project/reportlab/5.0.1/) | `5.0.1` | uv.lock | BSD license (see license.txt for details), Copyright (c) 2000-2025, ReportLab Inc. |
| [requests](https://pypi.org/project/requests/2.34.0/) | `2.34.0` | uv.lock | Apache-2.0 |
| [requests-mock](https://pypi.org/project/requests-mock/1.12.1/) | `1.12.1` | uv.lock | Apache-2 |
| [requests-toolbelt](https://pypi.org/project/requests-toolbelt/1.0.0/) | `1.0.0` | uv.lock | Apache 2.0 |
| [resend](https://pypi.org/project/resend/2.23.0/) | `2.23.0` | uv.lock | MIT License |
| [responses](https://pypi.org/project/responses/0.26.0/) | `0.26.0` | uv.lock | Apache 2.0 |
| [respx](https://pypi.org/project/respx/0.22.0/) | `0.22.0` | uv.lock | BSD-3-Clause |
| [restrictedpython](https://pypi.org/project/restrictedpython/8.5/) | `8.5` | uv.lock | ZPL-2.1 |
| [rfc3339-validator](https://pypi.org/project/rfc3339-validator/0.1.4/) | `0.1.4` | uv.lock | MIT license |
| [rich](https://pypi.org/project/rich/13.9.4/) | `13.9.4` | uv.lock | MIT |
| [roman-numerals](https://pypi.org/project/roman-numerals/4.1.0/) | `4.1.0` | uv.lock | 0BSD OR CC0-1.0 |
| [rpds-py](https://pypi.org/project/rpds-py/0.30.0/) | `0.30.0` | uv.lock | MIT |
| [rq](https://pypi.org/project/rq/2.7.0/) | `2.7.0` | uv.lock | BSD-2-Clause |
| [ruff](https://pypi.org/project/ruff/0.15.3/) | `0.15.3` | uv.lock | MIT License |
| [s3transfer](https://pypi.org/project/s3transfer/0.19.3/) | `0.19.3` | uv.lock | Apache License 2.0 |
| [scikit-learn](https://pypi.org/project/scikit-learn/1.7.2/) | `1.7.2` | uv.lock | BSD-3-Clause |
| [scikit-learn](https://pypi.org/project/scikit-learn/1.8.0/) | `1.8.0` | uv.lock | BSD-3-Clause |
| [scipy](https://pypi.org/project/scipy/1.15.3/) | `1.15.3` | uv.lock | BSD License |
| [scipy](https://pypi.org/project/scipy/1.17.1/) | `1.17.1` | uv.lock | BSD License |
| [secretstorage](https://pypi.org/project/secretstorage/3.5.0/) | `3.5.0` | uv.lock | BSD-3-Clause |
| [semantic-router](https://pypi.org/project/semantic-router/0.1.15/) | `0.1.15` | uv.lock | MIT |
| [sentry-sdk](https://pypi.org/project/sentry-sdk/2.21.0/) | `2.21.0` | uv.lock | MIT |
| [setuptools](https://pypi.org/project/setuptools/84.1.0/) | `84.1.0` | uv.lock | MIT |
| [simple-websocket](https://pypi.org/project/simple-websocket/1.1.0/) | `1.1.0` | uv.lock | MIT License |
| [six](https://pypi.org/project/six/1.17.0/) | `1.17.0` | uv.lock | MIT |
| [skops](https://pypi.org/project/skops/0.14.0/) | `0.14.0` | uv.lock | MIT |
| [smithy-aws-core](https://pypi.org/project/smithy-aws-core/0.11.0/) | `0.11.0` | uv.lock | Apache License 2.0 |
| [smithy-aws-event-stream](https://pypi.org/project/smithy-aws-event-stream/0.3.0/) | `0.3.0` | uv.lock | Apache License 2.0 |
| [smithy-core](https://pypi.org/project/smithy-core/0.8.1/) | `0.8.1` | uv.lock | Apache License 2.0 |
| [smithy-http](https://pypi.org/project/smithy-http/0.5.0/) | `0.5.0` | uv.lock | Apache License 2.0 |
| [smithy-json](https://pypi.org/project/smithy-json/0.3.0/) | `0.3.0` | uv.lock | Apache License 2.0 |
| [smmap](https://pypi.org/project/smmap/5.0.3/) | `5.0.3` | uv.lock | BSD-3-Clause |
| [sniffio](https://pypi.org/project/sniffio/1.3.1/) | `1.3.1` | uv.lock | MIT OR Apache-2.0 |
| [snowballstemmer](https://pypi.org/project/snowballstemmer/3.0.1/) | `3.0.1` | uv.lock | BSD-3-Clause |
| [sortedcontainers](https://pypi.org/project/sortedcontainers/2.4.0/) | `2.4.0` | uv.lock | Apache 2.0 |
| [soundfile](https://pypi.org/project/soundfile/0.12.1/) | `0.12.1` | uv.lock | BSD-3-Clause |
| [soupsieve](https://pypi.org/project/soupsieve/2.9.2/) | `2.9.2` | uv.lock | MIT |
| [sphinx](https://pypi.org/project/sphinx/8.1.3/) | `8.1.3` | uv.lock | BSD License |
| [sphinx](https://pypi.org/project/sphinx/9.0.4/) | `9.0.4` | uv.lock | BSD-2-Clause |
| [sphinx](https://pypi.org/project/sphinx/9.1.0/) | `9.1.0` | uv.lock | BSD-2-Clause |
| [sphinxcontrib-applehelp](https://pypi.org/project/sphinxcontrib-applehelp/2.0.0/) | `2.0.0` | uv.lock | BSD License |
| [sphinxcontrib-devhelp](https://pypi.org/project/sphinxcontrib-devhelp/2.0.0/) | `2.0.0` | uv.lock | BSD License |
| [sphinxcontrib-htmlhelp](https://pypi.org/project/sphinxcontrib-htmlhelp/2.1.0/) | `2.1.0` | uv.lock | BSD License |
| [sphinxcontrib-jsmath](https://pypi.org/project/sphinxcontrib-jsmath/1.0.1/) | `1.0.1` | uv.lock | BSD |
| [sphinxcontrib-qthelp](https://pypi.org/project/sphinxcontrib-qthelp/2.0.0/) | `2.0.0` | uv.lock | BSD License |
| [sphinxcontrib-serializinghtml](https://pypi.org/project/sphinxcontrib-serializinghtml/2.0.0/) | `2.0.0` | uv.lock | BSD License |
| [sqlalchemy](https://pypi.org/project/sqlalchemy/2.0.49/) | `2.0.49` | uv.lock | MIT |
| [sqlparse](https://pypi.org/project/sqlparse/0.6.0/) | `0.6.0` | uv.lock | BSD License |
| [sse-starlette](https://pypi.org/project/sse-starlette/3.4.4/) | `3.4.4` | uv.lock | BSD-3-Clause |
| [standard-aifc](https://pypi.org/project/standard-aifc/3.13.0/) | `3.13.0` | uv.lock | PSF-2.0 |
| [standard-chunk](https://pypi.org/project/standard-chunk/3.13.0/) | `3.13.0` | uv.lock | PSF-2.0 |
| [standard-sunau](https://pypi.org/project/standard-sunau/3.13.0/) | `3.13.0` | uv.lock | PSF-2.0 |
| [starlette](https://pypi.org/project/starlette/1.3.1/) | `1.3.1` | uv.lock | BSD-3-Clause |
| [tabulate](https://pypi.org/project/tabulate/0.9.0/) | `0.9.0` | uv.lock | MIT |
| [taskgroup](https://pypi.org/project/taskgroup/0.2.2/) | `0.2.2` | uv.lock | MIT License |
| [tenacity](https://pypi.org/project/tenacity/8.5.0/) | `8.5.0` | uv.lock | Apache 2.0 |
| [threadpoolctl](https://pypi.org/project/threadpoolctl/3.6.0/) | `3.6.0` | uv.lock | BSD-3-Clause |
| [tiktoken](https://pypi.org/project/tiktoken/0.12.0/) | `0.12.0` | uv.lock | MIT |
| [tokenizers](https://pypi.org/project/tokenizers/0.23.1/) | `0.23.1` | uv.lock | Apache Software License |
| [tomli](https://pypi.org/project/tomli/2.4.1/) | `2.4.1` | uv.lock | MIT |
| [tomlkit](https://pypi.org/project/tomlkit/0.15.0/) | `0.15.0` | uv.lock | MIT |
| [tornado](https://pypi.org/project/tornado/6.5.10/) | `6.5.10` | uv.lock | Apache-2.0 |
| [tqdm](https://pypi.org/project/tqdm/4.67.3/) | `4.67.3` | uv.lock | MPL-2.0 AND MIT |
| [traceloop-sdk](https://pypi.org/project/traceloop-sdk/0.34.0/) | `0.34.0` | uv.lock | Apache-2.0 |
| [truststore](https://pypi.org/project/truststore/0.10.4/) | `0.10.4` | uv.lock | MIT |
| [types-awscrt](https://pypi.org/project/types-awscrt/0.34.1/) | `0.34.1` | uv.lock | MIT |
| [types-boto3](https://pypi.org/project/types-boto3/1.43.30/) | `1.43.30` | uv.lock | MIT |
| [types-boto3-bedrock](https://pypi.org/project/types-boto3-bedrock/1.43.26/) | `1.43.26` | uv.lock | MIT |
| [types-boto3-bedrock-agent](https://pypi.org/project/types-boto3-bedrock-agent/1.43.0/) | `1.43.0` | uv.lock | MIT |
| [types-boto3-bedrock-runtime](https://pypi.org/project/types-boto3-bedrock-runtime/1.43.30/) | `1.43.30` | uv.lock | MIT |
| [types-boto3-kms](https://pypi.org/project/types-boto3-kms/1.43.12/) | `1.43.12` | uv.lock | MIT |
| [types-boto3-s3](https://pypi.org/project/types-boto3-s3/1.43.14/) | `1.43.14` | uv.lock | MIT |
| [types-boto3-sagemaker-runtime](https://pypi.org/project/types-boto3-sagemaker-runtime/1.43.29/) | `1.43.29` | uv.lock | MIT |
| [types-boto3-sts](https://pypi.org/project/types-boto3-sts/1.43.0/) | `1.43.0` | uv.lock | MIT |
| [types-cffi](https://pypi.org/project/types-cffi/2.0.0.20260508/) | `2.0.0.20260508` | uv.lock | Apache-2.0 |
| [types-pyopenssl](https://pypi.org/project/types-pyopenssl/24.1.0.20240722/) | `24.1.0.20240722` | uv.lock | Apache-2.0 license |
| [types-pyyaml](https://pypi.org/project/types-pyyaml/6.0.12.20250915/) | `6.0.12.20250915` | uv.lock | Apache-2.0 |
| [types-redis](https://pypi.org/project/types-redis/4.6.0.20241004/) | `4.6.0.20241004` | uv.lock | Apache-2.0 |
| [types-requests](https://pypi.org/project/types-requests/2.32.4.20260107/) | `2.32.4.20260107` | uv.lock | Apache-2.0 |
| [types-s3transfer](https://pypi.org/project/types-s3transfer/0.16.0/) | `0.16.0` | uv.lock | MIT |
| [types-setuptools](https://pypi.org/project/types-setuptools/75.8.0.20250225/) | `75.8.0.20250225` | uv.lock | Apache-2.0 |
| [typing-extensions](https://pypi.org/project/typing-extensions/4.15.0/) | `4.15.0` | uv.lock | PSF-2.0 |
| [typing-inspect](https://pypi.org/project/typing-inspect/0.9.0/) | `0.9.0` | uv.lock | MIT |
| [typing-inspection](https://pypi.org/project/typing-inspection/0.4.2/) | `0.4.2` | uv.lock | MIT |
| [tzdata](https://pypi.org/project/tzdata/2026.2/) | `2026.2` | uv.lock | Apache-2.0 |
| [tzlocal](https://pypi.org/project/tzlocal/5.3.1/) | `5.3.1` | uv.lock | MIT |
| [uritemplate](https://pypi.org/project/uritemplate/4.2.0/) | `4.2.0` | uv.lock | BSD 3-Clause OR Apache-2.0 |
| [urllib3](https://pypi.org/project/urllib3/2.8.0/) | `2.8.0` | uv.lock | MIT |
| [uuid-utils](https://pypi.org/project/uuid-utils/0.15.0/) | `0.15.0` | uv.lock | BSD-3-Clause |
| [uvicorn](https://pypi.org/project/uvicorn/0.51.0/) | `0.51.0` | uv.lock | BSD-3-Clause |
| [uvloop](https://pypi.org/project/uvloop/0.22.1/) | `0.22.1` | uv.lock | MIT |
| [vcrpy](https://pypi.org/project/vcrpy/8.2.1/) | `8.2.1` | uv.lock | MIT |
| [waitress](https://pypi.org/project/waitress/3.0.2/) | `3.0.2` | uv.lock | ZPL 2.1 |
| [wcwidth](https://pypi.org/project/wcwidth/0.7.0/) | `0.7.0` | uv.lock | MIT |
| [websocket-client](https://pypi.org/project/websocket-client/1.9.0/) | `1.9.0` | uv.lock | Apache-2.0 |
| [websockets](https://pypi.org/project/websockets/15.0.1/) | `15.0.1` | uv.lock | BSD-3-Clause |
| [werkzeug](https://pypi.org/project/werkzeug/3.1.9/) | `3.1.9` | uv.lock | BSD-3-Clause |
| [wrapt](https://pypi.org/project/wrapt/1.17.3/) | `1.17.3` | uv.lock | BSD |
| [wsproto](https://pypi.org/project/wsproto/1.3.2/) | `1.3.2` | uv.lock | MIT |
| [xmlsec](https://pypi.org/project/xmlsec/1.3.17/) | `1.3.17` | uv.lock | MIT |
| [xxhash](https://pypi.org/project/xxhash/3.7.0/) | `3.7.0` | uv.lock | BSD |
| [yarl](https://pypi.org/project/yarl/1.25.1/) | `1.25.1` | uv.lock | Apache-2.0 |
| [zipp](https://pypi.org/project/zipp/3.23.1/) | `3.23.1` | uv.lock | MIT |
| [zope-event](https://pypi.org/project/zope-event/6.2/) | `6.2` | uv.lock | ZPL-2.1 |
| [zope-interface](https://pypi.org/project/zope-interface/8.5/) | `8.5` | uv.lock | ZPL-2.1 |
| [zstandard](https://pypi.org/project/zstandard/0.25.0/) | `0.25.0` | uv.lock | BSD-3-Clause |

## Admin agent

The Dockerfile installs [these separately pinned requirements](https://github.com/BerriAI/litellm-admin-agent/blob/5661c805ce479a0cf11b842ea133cf8d22cd7e34/requirements.txt) in an isolated environment.

| Package | Version or constraint | Source | License metadata |
| --- | --- | --- | --- |
| [aiohappyeyeballs](https://pypi.org/project/aiohappyeyeballs/2.7.1/) | `2.7.1` | Admin agent | PSF-2.0 |
| [aiohttp](https://pypi.org/project/aiohttp/3.14.5/) | `3.14.5` | Admin agent | Apache-2.0 AND MIT |
| [aiosignal](https://pypi.org/project/aiosignal/1.4.0/) | `1.4.0` | Admin agent | Apache 2.0 |
| [annotated-types](https://pypi.org/project/annotated-types/0.8.0/) | `0.8.0` | Admin agent | MIT |
| [anyio](https://pypi.org/project/anyio/4.15.1/) | `4.15.1` | Admin agent | MIT |
| [attrs](https://pypi.org/project/attrs/26.1.0/) | `26.1.0` | Admin agent | MIT |
| [certifi](https://pypi.org/project/certifi/2026.10.19/) | `2026.10.19` | Admin agent | MPL-2.0 |
| [cffi](https://pypi.org/project/cffi/2.1.1/) | `2.1.1` | Admin agent | MIT-0 |
| [charset-normalizer](https://pypi.org/project/charset-normalizer/3.5.1/) | `3.5.1` | Admin agent | MIT |
| [click](https://pypi.org/project/click/8.5.0/) | `8.5.0` | Admin agent | BSD-3-Clause |
| [cryptography](https://pypi.org/project/cryptography/50.0.1/) | `50.0.1` | Admin agent | Apache-2.0 OR BSD-3-Clause |
| [frozenlist](https://pypi.org/project/frozenlist/1.8.0/) | `1.8.0` | Admin agent | Apache-2.0 |
| [griffelib](https://pypi.org/project/griffelib/2.3.0/) | `2.3.0` | Admin agent | ISC |
| [h11](https://pypi.org/project/h11/0.16.0/) | `0.16.0` | Admin agent | MIT |
| [httpcore2](https://pypi.org/project/httpcore2/2.13.0/) | `2.13.0` | Admin agent | BSD-3-Clause |
| [httpx2](https://pypi.org/project/httpx2/2.13.0/) | `2.13.0` | Admin agent | BSD-3-Clause |
| [idna](https://pypi.org/project/idna/3.20/) | `3.20` | Admin agent | BSD-3-Clause |
| [jiter](https://pypi.org/project/jiter/0.17.0/) | `0.17.0` | Admin agent | MIT |
| [jsonschema](https://pypi.org/project/jsonschema/4.26.0/) | `4.26.0` | Admin agent | MIT |
| [jsonschema-specifications](https://pypi.org/project/jsonschema-specifications/2025.9.1/) | `2025.9.1` | Admin agent | MIT |
| [mcp](https://pypi.org/project/mcp/2.2.0/) | `2.2.0` | Admin agent | MIT |
| [mcp-types](https://pypi.org/project/mcp-types/2.2.0/) | `2.2.0` | Admin agent | MIT |
| [multidict](https://pypi.org/project/multidict/6.9.1/) | `6.9.1` | Admin agent | Apache License 2.0 |
| [openai](https://pypi.org/project/openai/3.16.2/) | `3.16.2` | Admin agent | Apache-2.0 |
| [openai-agents](https://pypi.org/project/openai-agents/0.22.3/) | `0.22.3` | Admin agent | MIT |
| [opentelemetry-api](https://pypi.org/project/opentelemetry-api/1.44.0/) | `1.44.0` | Admin agent | Apache-2.0 |
| [propcache](https://pypi.org/project/propcache/0.5.4/) | `0.5.4` | Admin agent | Apache-2.0 |
| [pycparser](https://pypi.org/project/pycparser/3.0/) | `3.0` | Admin agent | BSD-3-Clause |
| [pydantic](https://pypi.org/project/pydantic/2.13.5/) | `2.13.5` | Admin agent | MIT |
| [pydantic-core](https://pypi.org/project/pydantic-core/2.46.5/) | `2.46.5` | Admin agent | MIT |
| [pyjwt](https://pypi.org/project/pyjwt/2.14.0/) | `2.14.0` | Admin agent | MIT |
| [python-dotenv](https://pypi.org/project/python-dotenv/1.2.3/) | `1.2.3` | Admin agent | BSD-3-Clause |
| [python-multipart](https://pypi.org/project/python-multipart/0.0.32/) | `0.0.32` | Admin agent | Apache-2.0 |
| [referencing](https://pypi.org/project/referencing/0.37.0/) | `0.37.0` | Admin agent | MIT |
| [requests](https://pypi.org/project/requests/2.34.2/) | `2.34.2` | Admin agent | Apache-2.0 |
| [rpds-py](https://pypi.org/project/rpds-py/2026.6.3/) | `2026.6.3` | Admin agent | MIT |
| [slack-sdk](https://pypi.org/project/slack-sdk/3.44.1/) | `3.44.1` | Admin agent | MIT |
| [sniffio](https://pypi.org/project/sniffio/1.3.1/) | `1.3.1` | Admin agent | MIT OR Apache-2.0 |
| [sse-starlette](https://pypi.org/project/sse-starlette/3.4.11/) | `3.4.11` | Admin agent | BSD-3-Clause |
| [starlette](https://pypi.org/project/starlette/1.6.0/) | `1.6.0` | Admin agent | BSD-3-Clause |
| [truststore](https://pypi.org/project/truststore/0.10.4/) | `0.10.4` | Admin agent | MIT |
| [typing-extensions](https://pypi.org/project/typing-extensions/4.16.0/) | `4.16.0` | Admin agent | PSF-2.0 |
| [typing-inspection](https://pypi.org/project/typing-inspection/0.4.4/) | `0.4.4` | Admin agent | MIT |
| [urllib3](https://pypi.org/project/urllib3/2.8.0/) | `2.8.0` | Admin agent | MIT |
| [uvicorn](https://pypi.org/project/uvicorn/0.53.0/) | `0.53.0` | Admin agent | BSD-3-Clause |
| [websockets](https://pypi.org/project/websockets/16.1.1/) | `16.1.1` | Admin agent | BSD-3-Clause |
| [yarl](https://pypi.org/project/yarl/1.25.1/) | `1.25.1` | Admin agent | Apache-2.0 |

## Dashboard build

Each row represents an installation path in `ui/litellm-dashboard/package-lock.json`.
Nested copies can repeat the same package and version. Includes optional and development entries.

| Package and version | npm license declaration |
| --- | --- |
| `@acemir/cssom@0.9.31` | MIT |
| `@adobe/css-tools@4.4.4` | MIT |
| `@alloc/quick-lru@5.2.0` | MIT |
| `@anthropic-ai/sdk@0.92.0` | MIT |
| `@asamuzakjp/css-color@4.1.2` | MIT |
| `@asamuzakjp/dom-selector@6.8.1` | MIT |
| `@asamuzakjp/nwsapi@2.3.9` | MIT |
| `@babel/code-frame@7.29.7` | MIT |
| `@babel/compat-data@7.29.7` | MIT |
| `@babel/core@7.29.7` | MIT |
| `json5@2.2.3` | MIT |
| `semver@6.3.1` | ISC |
| `@babel/generator@7.29.7` | MIT |
| `@babel/helper-compilation-targets@7.29.7` | MIT |
| `lru-cache@5.1.1` | ISC |
| `semver@6.3.1` | ISC |
| `@babel/helper-globals@7.29.7` | MIT |
| `@babel/helper-module-imports@7.29.7` | MIT |
| `@babel/helper-module-transforms@7.29.7` | MIT |
| `@babel/helper-string-parser@7.29.7` | MIT |
| `@babel/helper-validator-identifier@7.29.7` | MIT |
| `@babel/helper-validator-option@7.29.7` | MIT |
| `@babel/helpers@7.29.7` | MIT |
| `@babel/parser@7.29.7` | MIT |
| `@babel/runtime@7.29.2` | MIT |
| `@babel/template@7.29.7` | MIT |
| `@babel/traverse@7.29.7` | MIT |
| `@babel/types@7.29.7` | MIT |
| `@base-ui/react@1.6.0` | MIT |
| `@base-ui/utils@0.3.1` | MIT |
| `@bcoe/v8-coverage@1.0.2` | MIT |
| `@csstools/color-helpers@6.0.2` | MIT-0 |
| `@csstools/css-calc@3.2.0` | MIT |
| `@csstools/css-color-parser@4.1.0` | MIT |
| `@csstools/css-parser-algorithms@4.0.0` | MIT |
| `@csstools/css-syntax-patches-for-csstree@1.1.3` | MIT-0 |
| `@csstools/css-tokenizer@4.0.0` | MIT |
| `@emnapi/core@1.10.0` | MIT |
| `@emnapi/runtime@1.11.3` | MIT |
| `@emnapi/wasi-threads@1.2.1` | MIT |
| `@esbuild/aix-ppc64@0.28.1` | MIT |
| `@esbuild/android-arm@0.28.1` | MIT |
| `@esbuild/android-arm64@0.28.1` | MIT |
| `@esbuild/android-x64@0.28.1` | MIT |
| `@esbuild/darwin-arm64@0.28.1` | MIT |
| `@esbuild/darwin-x64@0.28.1` | MIT |
| `@esbuild/freebsd-arm64@0.28.1` | MIT |
| `@esbuild/freebsd-x64@0.28.1` | MIT |
| `@esbuild/linux-arm@0.28.1` | MIT |
| `@esbuild/linux-arm64@0.28.1` | MIT |
| `@esbuild/linux-ia32@0.28.1` | MIT |
| `@esbuild/linux-loong64@0.28.1` | MIT |
| `@esbuild/linux-mips64el@0.28.1` | MIT |
| `@esbuild/linux-ppc64@0.28.1` | MIT |
| `@esbuild/linux-riscv64@0.28.1` | MIT |
| `@esbuild/linux-s390x@0.28.1` | MIT |
| `@esbuild/linux-x64@0.28.1` | MIT |
| `@esbuild/netbsd-arm64@0.28.1` | MIT |
| `@esbuild/netbsd-x64@0.28.1` | MIT |
| `@esbuild/openbsd-arm64@0.28.1` | MIT |
| `@esbuild/openbsd-x64@0.28.1` | MIT |
| `@esbuild/openharmony-arm64@0.28.1` | MIT |
| `@esbuild/sunos-x64@0.28.1` | MIT |
| `@esbuild/win32-arm64@0.28.1` | MIT |
| `@esbuild/win32-ia32@0.28.1` | MIT |
| `@esbuild/win32-x64@0.28.1` | MIT |
| `@eslint-community/eslint-utils@4.9.1` | MIT |
| `eslint-visitor-keys@3.4.3` | Apache-2.0 |
| `@eslint-community/regexpp@4.12.2` | MIT |
| `@eslint/config-array@0.21.2` | Apache-2.0 |
| `@eslint/config-helpers@0.4.2` | Apache-2.0 |
| `@eslint/core@0.17.0` | Apache-2.0 |
| `@eslint/eslintrc@3.3.5` | MIT |
| `@eslint/js@9.39.2` | MIT |
| `@eslint/object-schema@2.1.7` | Apache-2.0 |
| `@eslint/plugin-kit@0.4.1` | Apache-2.0 |
| `@exodus/bytes@1.15.0` | MIT |
| `@floating-ui/core@1.8.0` | MIT |
| `@floating-ui/dom@1.8.0` | MIT |
| `@floating-ui/react-dom@2.1.9` | MIT |
| `@floating-ui/utils@0.2.12` | MIT |
| `@handlewithcare/react-prosemirror@3.2.9` | Apache-2.0 |
| `@headlessui/tailwindcss@0.2.2` | MIT |
| `@heroicons/react@1.0.6` | MIT |
| `@hookform/resolvers@5.4.0` | MIT |
| `@humanfs/core@0.19.2` | Apache-2.0 |
| `@humanfs/node@0.16.8` | Apache-2.0 |
| `@humanfs/types@0.15.0` | Apache-2.0 |
| `@humanwhocodes/module-importer@1.0.1` | Apache-2.0 |
| `@humanwhocodes/retry@0.4.3` | Apache-2.0 |
| `@img/colour@1.1.0` | MIT |
| `@img/sharp-darwin-arm64@0.35.5` | Apache-2.0 |
| `@img/sharp-darwin-x64@0.35.5` | Apache-2.0 |
| `@img/sharp-freebsd-wasm32@0.35.5` | Apache-2.0 |
| `@img/sharp-libvips-darwin-arm64@1.3.4` | LGPL-3.0-or-later |
| `@img/sharp-libvips-darwin-x64@1.3.4` | LGPL-3.0-or-later |
| `@img/sharp-libvips-linux-arm@1.3.4` | LGPL-3.0-or-later |
| `@img/sharp-libvips-linux-arm64@1.3.4` | LGPL-3.0-or-later |
| `@img/sharp-libvips-linux-ppc64@1.3.4` | LGPL-3.0-or-later |
| `@img/sharp-libvips-linux-riscv64@1.3.4` | LGPL-3.0-or-later |
| `@img/sharp-libvips-linux-s390x@1.3.4` | LGPL-3.0-or-later |
| `@img/sharp-libvips-linux-x64@1.3.4` | LGPL-3.0-or-later |
| `@img/sharp-libvips-linuxmusl-arm64@1.3.4` | LGPL-3.0-or-later |
| `@img/sharp-libvips-linuxmusl-x64@1.3.4` | LGPL-3.0-or-later |
| `@img/sharp-linux-arm@0.35.5` | Apache-2.0 |
| `@img/sharp-linux-arm64@0.35.5` | Apache-2.0 |
| `@img/sharp-linux-ppc64@0.35.5` | Apache-2.0 |
| `@img/sharp-linux-riscv64@0.35.5` | Apache-2.0 |
| `@img/sharp-linux-s390x@0.35.5` | Apache-2.0 |
| `@img/sharp-linux-x64@0.35.5` | Apache-2.0 |
| `@img/sharp-linuxmusl-arm64@0.35.5` | Apache-2.0 |
| `@img/sharp-linuxmusl-x64@0.35.5` | Apache-2.0 |
| `@img/sharp-wasm32@0.35.5` | Apache-2.0 AND LGPL-3.0-or-later AND MIT |
| `@img/sharp-webcontainers-wasm32@0.35.5` | Apache-2.0 |
| `@img/sharp-win32-arm64@0.35.5` | Apache-2.0 AND LGPL-3.0-or-later |
| `@img/sharp-win32-ia32@0.35.5` | Apache-2.0 AND LGPL-3.0-or-later |
| `@img/sharp-win32-x64@0.35.5` | Apache-2.0 AND LGPL-3.0-or-later |
| `@jridgewell/gen-mapping@0.3.13` | MIT |
| `@jridgewell/remapping@2.3.5` | MIT |
| `@jridgewell/resolve-uri@3.1.2` | MIT |
| `@jridgewell/sourcemap-codec@1.5.5` | MIT |
| `@jridgewell/trace-mapping@0.3.31` | MIT |
| `@napi-rs/wasm-runtime@1.1.6` | MIT |
| `@next/env@16.4.1` | MIT |
| `@next/eslint-plugin-next@16.3.3` | MIT |
| `@next/swc-darwin-arm64@16.4.1` | MIT |
| `@next/swc-darwin-x64@16.4.1` | MIT |
| `@next/swc-linux-arm64-gnu@16.4.1` | MIT |
| `@next/swc-linux-arm64-musl@16.4.1` | MIT |
| `@next/swc-linux-x64-gnu@16.4.1` | MIT |
| `@next/swc-linux-x64-musl@16.4.1` | MIT |
| `@next/swc-win32-arm64-msvc@16.4.1` | MIT |
| `@next/swc-win32-x64-msvc@16.4.1` | MIT |
| `@nodelib/fs.scandir@2.1.5` | MIT |
| `@nodelib/fs.stat@2.0.5` | MIT |
| `@nodelib/fs.walk@1.2.8` | MIT |
| `@nolyfill/is-core-module@1.0.39` | MIT |
| `@oxc-resolver/binding-android-arm-eabi@11.19.1` | MIT |
| `@oxc-resolver/binding-android-arm64@11.19.1` | MIT |
| `@oxc-resolver/binding-darwin-arm64@11.19.1` | MIT |
| `@oxc-resolver/binding-darwin-x64@11.19.1` | MIT |
| `@oxc-resolver/binding-freebsd-x64@11.19.1` | MIT |
| `@oxc-resolver/binding-linux-arm-gnueabihf@11.19.1` | MIT |
| `@oxc-resolver/binding-linux-arm-musleabihf@11.19.1` | MIT |
| `@oxc-resolver/binding-linux-arm64-gnu@11.19.1` | MIT |
| `@oxc-resolver/binding-linux-arm64-musl@11.19.1` | MIT |
| `@oxc-resolver/binding-linux-ppc64-gnu@11.19.1` | MIT |
| `@oxc-resolver/binding-linux-riscv64-gnu@11.19.1` | MIT |
| `@oxc-resolver/binding-linux-riscv64-musl@11.19.1` | MIT |
| `@oxc-resolver/binding-linux-s390x-gnu@11.19.1` | MIT |
| `@oxc-resolver/binding-linux-x64-gnu@11.19.1` | MIT |
| `@oxc-resolver/binding-linux-x64-musl@11.19.1` | MIT |
| `@oxc-resolver/binding-openharmony-arm64@11.19.1` | MIT |
| `@oxc-resolver/binding-wasm32-wasi@11.19.1` | MIT |
| `@oxc-resolver/binding-win32-arm64-msvc@11.19.1` | MIT |
| `@oxc-resolver/binding-win32-ia32-msvc@11.19.1` | MIT |
| `@oxc-resolver/binding-win32-x64-msvc@11.19.1` | MIT |
| `@polka/url@1.0.0-next.29` | MIT |
| `@redocly/ajv@8.11.2` | MIT |
| `json-schema-traverse@1.0.0` | MIT |
| `@redocly/config@0.22.0` | MIT |
| `@redocly/openapi-core@1.34.15` | MIT |
| `@reduxjs/toolkit@2.12.0` | MIT |
| `@rollup/rollup-android-arm-eabi@4.61.1` | MIT |
| `@rollup/rollup-android-arm64@4.61.1` | MIT |
| `@rollup/rollup-darwin-arm64@4.61.1` | MIT |
| `@rollup/rollup-darwin-x64@4.61.1` | MIT |
| `@rollup/rollup-freebsd-arm64@4.61.1` | MIT |
| `@rollup/rollup-freebsd-x64@4.61.1` | MIT |
| `@rollup/rollup-linux-arm-gnueabihf@4.61.1` | MIT |
| `@rollup/rollup-linux-arm-musleabihf@4.61.1` | MIT |
| `@rollup/rollup-linux-arm64-gnu@4.61.1` | MIT |
| `@rollup/rollup-linux-arm64-musl@4.61.1` | MIT |
| `@rollup/rollup-linux-loong64-gnu@4.61.1` | MIT |
| `@rollup/rollup-linux-loong64-musl@4.61.1` | MIT |
| `@rollup/rollup-linux-ppc64-gnu@4.61.1` | MIT |
| `@rollup/rollup-linux-ppc64-musl@4.61.1` | MIT |
| `@rollup/rollup-linux-riscv64-gnu@4.61.1` | MIT |
| `@rollup/rollup-linux-riscv64-musl@4.61.1` | MIT |
| `@rollup/rollup-linux-s390x-gnu@4.61.1` | MIT |
| `@rollup/rollup-linux-x64-gnu@4.61.1` | MIT |
| `@rollup/rollup-linux-x64-musl@4.61.1` | MIT |
| `@rollup/rollup-openbsd-x64@4.61.1` | MIT |
| `@rollup/rollup-openharmony-arm64@4.61.1` | MIT |
| `@rollup/rollup-win32-arm64-msvc@4.61.1` | MIT |
| `@rollup/rollup-win32-ia32-msvc@4.61.1` | MIT |
| `@rollup/rollup-win32-x64-gnu@4.61.1` | MIT |
| `@rollup/rollup-win32-x64-msvc@4.61.1` | MIT |
| `@rtsao/scc@1.1.0` | MIT |
| `@shadcn/react@0.3.1` | MIT |
| `@standard-schema/spec@1.1.0` | MIT |
| `@standard-schema/utils@0.3.0` | MIT |
| `@swc/helpers@0.5.23` | Apache-2.0 |
| `@tailwindcss/forms@0.5.11` | MIT |
| `@tailwindcss/node@4.3.2` | MIT |
| `@tailwindcss/oxide@4.3.2` | MIT |
| `@tailwindcss/oxide-android-arm64@4.3.2` | MIT |
| `@tailwindcss/oxide-darwin-arm64@4.3.2` | MIT |
| `@tailwindcss/oxide-darwin-x64@4.3.2` | MIT |
| `@tailwindcss/oxide-freebsd-x64@4.3.2` | MIT |
| `@tailwindcss/oxide-linux-arm-gnueabihf@4.3.2` | MIT |
| `@tailwindcss/oxide-linux-arm64-gnu@4.3.2` | MIT |
| `@tailwindcss/oxide-linux-arm64-musl@4.3.2` | MIT |
| `@tailwindcss/oxide-linux-x64-gnu@4.3.2` | MIT |
| `@tailwindcss/oxide-linux-x64-musl@4.3.2` | MIT |
| `@tailwindcss/oxide-wasm32-wasi@4.3.2` | MIT |
| `@emnapi/core@1.11.1` | MIT |
| `@emnapi/runtime@1.11.1` | MIT |
| `@emnapi/wasi-threads@1.2.2` | MIT |
| `@napi-rs/wasm-runtime@1.1.4` | MIT |
| `@tybys/wasm-util@0.10.2` | MIT |
| `tslib@2.8.1` | 0BSD |
| `@tailwindcss/oxide-win32-arm64-msvc@4.3.2` | MIT |
| `@tailwindcss/oxide-win32-x64-msvc@4.3.2` | MIT |
| `@tailwindcss/postcss@4.3.2` | MIT |
| `@tanstack/devtools-event-client@0.4.4` | MIT |
| `@tanstack/pacer@0.21.1` | MIT |
| `@tanstack/query-core@5.100.7` | MIT |
| `@tanstack/react-pacer@0.22.1` | MIT |
| `@tanstack/react-query@5.100.7` | MIT |
| `@tanstack/react-store@0.11.1` | MIT |
| `@tanstack/react-table@8.21.3` | MIT |
| `@tanstack/react-virtual@3.14.13` | MIT |
| `@tanstack/store@0.11.1` | MIT |
| `@tanstack/table-core@8.21.3` | MIT |
| `@tanstack/virtual-core@3.17.11` | MIT |
| `@testing-library/dom@10.4.1` | MIT |
| `@testing-library/jest-dom@6.9.1` | MIT |
| `dom-accessibility-api@0.6.3` | MIT |
| `@testing-library/react@16.3.2` | MIT |
| `@testing-library/user-event@14.6.1` | MIT |
| `@tybys/wasm-util@0.10.3` | MIT |
| `@types/aria-query@5.0.4` | MIT |
| `@types/chai@5.2.3` | MIT |
| `@types/d3-array@3.2.2` | MIT |
| `@types/d3-color@3.1.3` | MIT |
| `@types/d3-ease@3.0.2` | MIT |
| `@types/d3-interpolate@3.0.4` | MIT |
| `@types/d3-path@3.1.1` | MIT |
| `@types/d3-scale@4.0.9` | MIT |
| `@types/d3-shape@3.1.8` | MIT |
| `@types/d3-time@3.0.4` | MIT |
| `@types/d3-timer@3.0.2` | MIT |
| `@types/debug@4.1.13` | MIT |
| `@types/deep-eql@4.0.2` | MIT |
| `@types/estree@1.0.9` | MIT |
| `@types/estree-jsx@1.0.5` | MIT |
| `@types/hast@3.0.4` | MIT |
| `@types/json-schema@7.0.15` | MIT |
| `@types/json5@0.0.29` | MIT |
| `@types/mdast@4.0.4` | MIT |
| `@types/ms@2.1.0` | MIT |
| `@types/node@20.19.37` | MIT |
| `@types/papaparse@5.5.2` | MIT |
| `@types/react@19.2.18` | MIT |
| `@types/react-copy-to-clipboard@5.0.7` | MIT |
| `@types/react-dom@19.2.4` | MIT |
| `@types/react-syntax-highlighter@15.5.13` | MIT |
| `@types/unist@3.0.3` | MIT |
| `@types/use-sync-external-store@0.0.6` | MIT |
| `@typescript-eslint/eslint-plugin@8.60.1` | MIT |
| `ignore@7.0.5` | MIT |
| `@typescript-eslint/parser@8.60.1` | MIT |
| `@typescript-eslint/project-service@8.60.1` | MIT |
| `@typescript-eslint/scope-manager@8.60.1` | MIT |
| `@typescript-eslint/tsconfig-utils@8.60.1` | MIT |
| `@typescript-eslint/type-utils@8.60.1` | MIT |
| `@typescript-eslint/types@8.60.1` | MIT |
| `@typescript-eslint/typescript-estree@8.60.1` | MIT |
| `@typescript-eslint/utils@8.60.1` | MIT |
| `@typescript-eslint/visitor-keys@8.60.1` | MIT |
| `eslint-visitor-keys@5.0.1` | Apache-2.0 |
| `@ungap/structured-clone@1.3.0` | ISC |
| `@unrs/resolver-binding-android-arm-eabi@1.11.1` | MIT |
| `@unrs/resolver-binding-android-arm64@1.11.1` | MIT |
| `@unrs/resolver-binding-darwin-arm64@1.11.1` | MIT |
| `@unrs/resolver-binding-darwin-x64@1.11.1` | MIT |
| `@unrs/resolver-binding-freebsd-x64@1.11.1` | MIT |
| `@unrs/resolver-binding-linux-arm-gnueabihf@1.11.1` | MIT |
| `@unrs/resolver-binding-linux-arm-musleabihf@1.11.1` | MIT |
| `@unrs/resolver-binding-linux-arm64-gnu@1.11.1` | MIT |
| `@unrs/resolver-binding-linux-arm64-musl@1.11.1` | MIT |
| `@unrs/resolver-binding-linux-ppc64-gnu@1.11.1` | MIT |
| `@unrs/resolver-binding-linux-riscv64-gnu@1.11.1` | MIT |
| `@unrs/resolver-binding-linux-riscv64-musl@1.11.1` | MIT |
| `@unrs/resolver-binding-linux-s390x-gnu@1.11.1` | MIT |
| `@unrs/resolver-binding-linux-x64-gnu@1.11.1` | MIT |
| `@unrs/resolver-binding-linux-x64-musl@1.11.1` | MIT |
| `@unrs/resolver-binding-wasm32-wasi@1.11.1` | MIT |
| `@napi-rs/wasm-runtime@0.2.12` | MIT |
| `@unrs/resolver-binding-win32-arm64-msvc@1.11.1` | MIT |
| `@unrs/resolver-binding-win32-ia32-msvc@1.11.1` | MIT |
| `@unrs/resolver-binding-win32-x64-msvc@1.11.1` | MIT |
| `@vitest/coverage-v8@4.1.12` | MIT |
| `@vitest/expect@4.1.12` | MIT |
| `@vitest/mocker@4.1.12` | MIT |
| `@vitest/pretty-format@4.1.12` | MIT |
| `@vitest/runner@4.1.12` | MIT |
| `@vitest/snapshot@4.1.12` | MIT |
| `@vitest/spy@4.1.12` | MIT |
| `@vitest/ui@4.1.12` | MIT |
| `@vitest/utils@4.1.12` | MIT |
| `acorn@8.16.0` | MIT |
| `acorn-jsx@5.3.2` | MIT |
| `agent-base@7.1.4` | MIT |
| `ajv@6.15.0` | MIT |
| `ansi-colors@4.1.3` | MIT |
| `ansi-regex@5.0.1` | MIT |
| `ansi-styles@4.3.0` | MIT |
| `argparse@2.0.1` | Python-2.0 |
| `aria-query@5.3.0` | Apache-2.0 |
| `array-buffer-byte-length@1.0.2` | MIT |
| `array-includes@3.1.9` | MIT |
| `array.prototype.findlast@1.2.5` | MIT |
| `array.prototype.findlastindex@1.2.6` | MIT |
| `array.prototype.flat@1.3.3` | MIT |
| `array.prototype.flatmap@1.3.3` | MIT |
| `array.prototype.tosorted@1.1.4` | MIT |
| `arraybuffer.prototype.slice@1.0.4` | MIT |
| `assertion-error@2.0.1` | MIT |
| `ast-types-flow@0.0.8` | MIT |
| `ast-v8-to-istanbul@1.0.5` | MIT |
| `js-tokens@10.0.0` | MIT |
| `async-function@1.0.0` | MIT |
| `available-typed-arrays@1.0.7` | MIT |
| `axe-core@4.11.4` | MPL-2.0 |
| `axobject-query@4.1.0` | Apache-2.0 |
| `bail@2.0.2` | MIT |
| `balanced-match@4.0.4` | MIT |
| `baseline-browser-mapping@2.11.20` | Apache-2.0 |
| `bidi-js@1.0.3` | MIT |
| `brace-expansion@5.0.12` | MIT |
| `braces@3.0.3` | MIT |
| `browserslist@4.28.8` | MIT |
| `call-bind@1.0.9` | MIT |
| `call-bind-apply-helpers@1.0.2` | MIT |
| `call-bound@1.0.4` | MIT |
| `callsites@3.1.0` | MIT |
| `caniuse-lite@1.0.30001810` | CC-BY-4.0 |
| `ccount@2.0.1` | MIT |
| `chai@6.2.2` | MIT |
| `chalk@4.1.2` | MIT |
| `change-case@5.4.4` | MIT |
| `character-entities@2.0.2` | MIT |
| `character-entities-html4@2.1.0` | MIT |
| `character-entities-legacy@3.0.0` | MIT |
| `character-reference-invalid@2.0.1` | MIT |
| `class-variance-authority@0.7.1` | Apache-2.0 |
| `classnames@2.5.1` | MIT |
| `client-only@0.0.1` | MIT |
| `clsx@2.1.1` | MIT |
| `color-convert@2.0.1` | MIT |
| `color-name@1.1.4` | MIT |
| `colorette@1.4.0` | MIT |
| `comma-separated-tokens@2.0.3` | MIT |
| `convert-source-map@2.0.0` | MIT |
| `copy-to-clipboard@3.3.3` | MIT |
| `cross-spawn@7.0.6` | MIT |
| `css-tree@3.2.1` | MIT |
| `css.escape@1.5.1` | MIT |
| `cssstyle@5.3.7` | MIT |
| `csstype@3.2.3` | MIT |
| `d3-array@3.2.4` | ISC |
| `d3-color@3.1.0` | ISC |
| `d3-ease@3.0.1` | BSD-3-Clause |
| `d3-format@3.1.2` | ISC |
| `d3-interpolate@3.0.1` | ISC |
| `d3-path@3.1.0` | ISC |
| `d3-scale@4.0.2` | ISC |
| `d3-shape@3.2.0` | ISC |
| `d3-time@3.1.0` | ISC |
| `d3-time-format@4.1.0` | ISC |
| `d3-timer@3.0.1` | ISC |
| `damerau-levenshtein@1.0.8` | BSD-2-Clause |
| `data-urls@6.0.1` | MIT |
| `whatwg-mimetype@5.0.0` | MIT |
| `data-view-buffer@1.0.2` | MIT |
| `data-view-byte-length@1.0.2` | MIT |
| `data-view-byte-offset@1.0.1` | MIT |
| `date-fns@4.4.0` | MIT |
| `dayjs@1.11.19` | MIT |
| `debug@4.4.3` | MIT |
| `decimal.js@10.6.0` | MIT |
| `decimal.js-light@2.5.1` | MIT |
| `decode-named-character-reference@1.3.0` | MIT |
| `deep-is@0.1.4` | MIT |
| `define-data-property@1.1.4` | MIT |
| `define-properties@1.2.1` | MIT |
| `dequal@2.0.3` | MIT |
| `detect-libc@2.1.2` | Apache-2.0 |
| `devlop@1.1.0` | MIT |
| `doctrine@2.1.0` | Apache-2.0 |
| `dom-accessibility-api@0.5.16` | MIT |
| `dunder-proto@1.0.1` | MIT |
| `electron-to-chromium@1.5.416` | ISC |
| `emoji-regex@9.2.2` | MIT |
| `enhanced-resolve@5.21.6` | MIT |
| `entities@8.0.0` | BSD-2-Clause |
| `es-abstract@1.24.2` | MIT |
| `es-define-property@1.0.1` | MIT |
| `es-errors@1.3.0` | MIT |
| `es-iterator-helpers@1.3.2` | MIT |
| `es-module-lexer@2.3.2` | MIT |
| `es-object-atoms@1.1.1` | MIT |
| `es-set-tostringtag@2.1.0` | MIT |
| `es-shim-unscopables@1.1.0` | MIT |
| `es-to-primitive@1.3.0` | MIT |
| `es-toolkit@1.49.0` | MIT |
| `esbuild@0.28.1` | MIT |
| `escalade@3.2.0` | MIT |
| `escape-string-regexp@4.0.0` | MIT |
| `eslint@9.39.2` | MIT |
| `eslint-config-next@16.3.3` | MIT |
| `globals@16.4.0` | MIT |
| `eslint-config-prettier@10.1.8` | MIT |
| `eslint-import-resolver-node@0.3.10` | MIT |
| `debug@3.2.7` | MIT |
| `eslint-import-resolver-typescript@3.10.1` | ISC |
| `eslint-module-utils@2.12.1` | MIT |
| `debug@3.2.7` | MIT |
| `eslint-plugin-import@2.32.0` | MIT |
| `debug@3.2.7` | MIT |
| `semver@6.3.1` | ISC |
| `eslint-plugin-jest-dom@5.10.1` | MIT |
| `eslint-plugin-jsx-a11y@6.10.2` | MIT |
| `aria-query@5.3.2` | Apache-2.0 |
| `eslint-plugin-react@7.37.5` | MIT |
| `eslint-plugin-react-hooks@7.1.1` | MIT |
| `semver@6.3.1` | ISC |
| `eslint-plugin-testing-library@7.16.2` | MIT |
| `eslint-plugin-unused-imports@4.3.0` | MIT |
| `eslint-scope@8.4.0` | BSD-2-Clause |
| `eslint-visitor-keys@4.2.1` | Apache-2.0 |
| `espree@10.4.0` | BSD-2-Clause |
| `esquery@1.7.0` | BSD-3-Clause |
| `esrecurse@4.3.0` | BSD-2-Clause |
| `estraverse@5.3.0` | BSD-2-Clause |
| `estree-util-is-identifier-name@3.0.0` | MIT |
| `estree-walker@3.0.3` | MIT |
| `esutils@2.0.3` | BSD-2-Clause |
| `eventemitter3@5.0.4` | MIT |
| `expect-type@1.4.0` | Apache-2.0 |
| `extend@3.0.2` | MIT |
| `fast-deep-equal@3.1.3` | MIT |
| `fast-glob@3.3.1` | MIT |
| `glob-parent@5.1.2` | ISC |
| `fast-json-stable-stringify@2.1.0` | MIT |
| `fast-levenshtein@2.0.6` | MIT |
| `fastq@1.20.1` | ISC |
| `fault@1.0.4` | MIT |
| `fd-package-json@2.0.0` | MIT |
| `fdir@6.5.0` | MIT |
| `fflate@0.8.3` | MIT |
| `file-entry-cache@8.0.0` | MIT |
| `fill-range@7.1.1` | MIT |
| `find-up@5.0.0` | MIT |
| `flat-cache@4.0.1` | MIT |
| `flatted@3.4.2` | ISC |
| `for-each@0.3.5` | MIT |
| `format@0.2.2` | MIT |
| `formatly@0.3.0` | MIT |
| `fsevents@2.3.2` | MIT |
| `function-bind@1.1.2` | MIT |
| `function.prototype.name@1.1.8` | MIT |
| `functions-have-names@1.2.3` | MIT |
| `generator-function@2.0.1` | MIT |
| `gensync@1.0.0-beta.2` | MIT |
| `get-intrinsic@1.3.0` | MIT |
| `get-proto@1.0.1` | MIT |
| `get-symbol-description@1.1.0` | MIT |
| `get-tsconfig@4.14.0` | MIT |
| `glob-parent@6.0.2` | ISC |
| `globals@14.0.0` | MIT |
| `globalthis@1.0.4` | MIT |
| `gopd@1.2.0` | MIT |
| `graceful-fs@4.2.11` | ISC |
| `has-bigints@1.1.0` | MIT |
| `has-flag@4.0.0` | MIT |
| `has-property-descriptors@1.0.2` | MIT |
| `has-proto@1.2.0` | MIT |
| `has-symbols@1.1.0` | MIT |
| `has-tostringtag@1.0.2` | MIT |
| `hasown@2.0.4` | MIT |
| `hast-util-parse-selector@2.2.5` | MIT |
| `hast-util-to-jsx-runtime@2.3.6` | MIT |
| `hast-util-whitespace@3.0.0` | MIT |
| `hastscript@6.0.0` | MIT |
| `@types/hast@2.3.10` | MIT |
| `@types/unist@2.0.11` | MIT |
| `comma-separated-tokens@1.0.8` | MIT |
| `property-information@5.6.0` | MIT |
| `space-separated-tokens@1.1.5` | MIT |
| `hermes-estree@0.25.1` | MIT |
| `hermes-parser@0.25.1` | MIT |
| `highlight.js@10.7.3` | BSD-3-Clause |
| `highlightjs-vue@1.0.0` | CC0-1.0 |
| `html-encoding-sniffer@6.0.0` | MIT |
| `html-escaper@2.0.2` | MIT |
| `html-url-attributes@3.0.1` | MIT |
| `http-proxy-agent@7.0.2` | MIT |
| `https-proxy-agent@7.0.6` | MIT |
| `ignore@5.3.2` | MIT |
| `immer@11.1.11` | MIT |
| `import-fresh@3.3.1` | MIT |
| `imurmurhash@0.1.4` | MIT |
| `indent-string@4.0.0` | MIT |
| `index-to-position@1.2.0` | MIT |
| `inline-style-parser@0.2.7` | MIT |
| `internal-slot@1.1.0` | MIT |
| `internmap@2.0.3` | ISC |
| `is-alphabetical@2.0.1` | MIT |
| `is-alphanumerical@2.0.1` | MIT |
| `is-array-buffer@3.0.5` | MIT |
| `is-async-function@2.1.1` | MIT |
| `is-bigint@1.1.0` | MIT |
| `is-boolean-object@1.2.2` | MIT |
| `is-bun-module@2.0.0` | MIT |
| `is-callable@1.2.7` | MIT |
| `is-core-module@2.16.2` | MIT |
| `is-data-view@1.0.2` | MIT |
| `is-date-object@1.1.0` | MIT |
| `is-decimal@2.0.1` | MIT |
| `is-extglob@2.1.1` | MIT |
| `is-finalizationregistry@1.1.1` | MIT |
| `is-generator-function@1.1.2` | MIT |
| `is-glob@4.0.3` | MIT |
| `is-hexadecimal@2.0.1` | MIT |
| `is-map@2.0.3` | MIT |
| `is-negative-zero@2.0.3` | MIT |
| `is-number@7.0.0` | MIT |
| `is-number-object@1.1.1` | MIT |
| `is-plain-obj@4.1.0` | MIT |
| `is-potential-custom-element-name@1.0.1` | MIT |
| `is-regex@1.2.1` | MIT |
| `is-set@2.0.3` | MIT |
| `is-shared-array-buffer@1.0.4` | MIT |
| `is-string@1.1.1` | MIT |
| `is-symbol@1.1.1` | MIT |
| `is-typed-array@1.1.15` | MIT |
| `is-weakmap@2.0.2` | MIT |
| `is-weakref@1.1.1` | MIT |
| `is-weakset@2.0.4` | MIT |
| `isarray@2.0.5` | MIT |
| `isexe@2.0.0` | ISC |
| `istanbul-lib-coverage@3.2.2` | BSD-3-Clause |
| `istanbul-lib-report@3.0.1` | BSD-3-Clause |
| `istanbul-reports@3.2.0` | BSD-3-Clause |
| `iterator.prototype@1.1.5` | MIT |
| `jiti@2.7.0` | MIT |
| `js-levenshtein@1.1.6` | MIT |
| `js-tokens@4.0.0` | MIT |
| `js-yaml@4.3.2` | MIT |
| `jsdom@27.4.0` | MIT |
| `jsesc@3.1.0` | MIT |
| `json-buffer@3.0.1` | MIT |
| `json-schema-to-ts@3.1.1` | MIT |
| `json-schema-traverse@0.4.1` | MIT |
| `json-stable-stringify-without-jsonify@1.0.1` | MIT |
| `json5@1.0.2` | MIT |
| `jsx-ast-utils@3.3.5` | MIT |
| `jwt-decode@4.0.0` | MIT |
| `keyv@4.5.4` | MIT |
| `knip@5.83.1` | ISC |
| `fast-glob@3.3.3` | MIT |
| `glob-parent@5.1.2` | ISC |
| `strip-json-comments@5.0.3` | MIT |
| `language-subtag-registry@0.3.23` | CC0-1.0 |
| `language-tags@1.0.9` | MIT |
| `levn@0.4.1` | MIT |
| `lightningcss@1.32.0` | MPL-2.0 |
| `lightningcss-android-arm64@1.32.0` | MPL-2.0 |
| `lightningcss-darwin-arm64@1.32.0` | MPL-2.0 |
| `lightningcss-darwin-x64@1.32.0` | MPL-2.0 |
| `lightningcss-freebsd-x64@1.32.0` | MPL-2.0 |
| `lightningcss-linux-arm-gnueabihf@1.32.0` | MPL-2.0 |
| `lightningcss-linux-arm64-gnu@1.32.0` | MPL-2.0 |
| `lightningcss-linux-arm64-musl@1.32.0` | MPL-2.0 |
| `lightningcss-linux-x64-gnu@1.32.0` | MPL-2.0 |
| `lightningcss-linux-x64-musl@1.32.0` | MPL-2.0 |
| `lightningcss-win32-arm64-msvc@1.32.0` | MPL-2.0 |
| `lightningcss-win32-x64-msvc@1.32.0` | MPL-2.0 |
| `locate-path@6.0.0` | MIT |
| `lodash.debounce@4.0.8` | MIT |
| `lodash.merge@4.6.2` | MIT |
| `longest-streak@3.1.0` | MIT |
| `loose-envify@1.4.0` | MIT |
| `lowlight@1.20.0` | MIT |
| `lru-cache@11.5.1` | BlueOak-1.0.0 |
| `lucide-react@0.513.0` | ISC |
| `lz-string@1.5.0` | MIT |
| `magic-string@0.30.21` | MIT |
| `magicast@0.5.4` | MIT |
| `make-dir@4.0.0` | MIT |
| `markdown-table@3.0.4` | MIT |
| `math-intrinsics@1.1.0` | MIT |
| `mdast-util-find-and-replace@3.0.2` | MIT |
| `escape-string-regexp@5.0.0` | MIT |
| `mdast-util-from-markdown@2.0.3` | MIT |
| `mdast-util-gfm@3.1.0` | MIT |
| `mdast-util-gfm-autolink-literal@2.0.1` | MIT |
| `mdast-util-gfm-footnote@2.1.0` | MIT |
| `mdast-util-gfm-strikethrough@2.0.0` | MIT |
| `mdast-util-gfm-table@2.0.0` | MIT |
| `mdast-util-gfm-task-list-item@2.0.0` | MIT |
| `mdast-util-mdx-expression@2.0.1` | MIT |
| `mdast-util-mdx-jsx@3.2.0` | MIT |
| `mdast-util-mdxjs-esm@2.0.1` | MIT |
| `mdast-util-phrasing@4.1.0` | MIT |
| `mdast-util-to-hast@13.2.1` | MIT |
| `mdast-util-to-markdown@2.1.2` | MIT |
| `mdast-util-to-string@4.0.0` | MIT |
| `mdn-data@2.27.1` | CC0-1.0 |
| `merge2@1.4.1` | MIT |
| `micromark@4.0.2` | MIT |
| `micromark-core-commonmark@2.0.3` | MIT |
| `micromark-extension-gfm@3.0.0` | MIT |
| `micromark-extension-gfm-autolink-literal@2.1.0` | MIT |
| `micromark-extension-gfm-footnote@2.1.0` | MIT |
| `micromark-extension-gfm-strikethrough@2.1.0` | MIT |
| `micromark-extension-gfm-table@2.1.1` | MIT |
| `micromark-extension-gfm-tagfilter@2.0.0` | MIT |
| `micromark-extension-gfm-task-list-item@2.1.0` | MIT |
| `micromark-factory-destination@2.0.1` | MIT |
| `micromark-factory-label@2.0.1` | MIT |
| `micromark-factory-space@2.0.1` | MIT |
| `micromark-factory-title@2.0.1` | MIT |
| `micromark-factory-whitespace@2.0.1` | MIT |
| `micromark-util-character@2.1.1` | MIT |
| `micromark-util-chunked@2.0.1` | MIT |
| `micromark-util-classify-character@2.0.1` | MIT |
| `micromark-util-combine-extensions@2.0.1` | MIT |
| `micromark-util-decode-numeric-character-reference@2.0.2` | MIT |
| `micromark-util-decode-string@2.0.1` | MIT |
| `micromark-util-encode@2.0.1` | MIT |
| `micromark-util-html-tag-name@2.0.1` | MIT |
| `micromark-util-normalize-identifier@2.0.1` | MIT |
| `micromark-util-resolve-all@2.0.1` | MIT |
| `micromark-util-sanitize-uri@2.0.1` | MIT |
| `micromark-util-subtokenize@2.1.0` | MIT |
| `micromark-util-symbol@2.0.1` | MIT |
| `micromark-util-types@2.0.2` | MIT |
| `micromatch@4.0.8` | MIT |
| `picomatch@2.3.2` | MIT |
| `min-indent@1.0.1` | MIT |
| `mini-svg-data-uri@1.4.4` | MIT |
| `minimatch@10.2.4` | BlueOak-1.0.0 |
| `minimist@1.2.8` | MIT |
| `moment@2.31.0` | MIT |
| `mrmime@2.0.1` | MIT |
| `ms@2.1.3` | MIT |
| `nanoid@3.3.18` | MIT |
| `napi-postinstall@0.3.4` | MIT |
| `natural-compare@1.4.0` | MIT |
| `next@16.4.1` | MIT |
| `next-themes@0.4.6` | MIT |
| `node-exports-info@1.6.0` | MIT |
| `semver@6.3.1` | ISC |
| `node-releases@2.0.54` | MIT |
| `nuqs@2.9.4` | MIT |
| `object-assign@4.1.1` | MIT |
| `object-inspect@1.13.4` | MIT |
| `object-keys@1.1.1` | MIT |
| `object.assign@4.1.7` | MIT |
| `object.entries@1.1.9` | MIT |
| `object.fromentries@2.0.8` | MIT |
| `object.groupby@1.0.3` | MIT |
| `object.values@1.2.1` | MIT |
| `obug@2.1.4` | MIT |
| `openai@6.49.0` | Apache-2.0 |
| `openapi-fetch@0.17.0` | MIT |
| `openapi-react-query@0.5.4` | MIT |
| `openapi-typescript@7.13.0` | MIT |
| `openapi-typescript-helpers@0.1.0` | MIT |
| `supports-color@10.2.2` | MIT |
| `optionator@0.9.4` | MIT |
| `orderedmap@2.1.1` | MIT |
| `own-keys@1.0.1` | MIT |
| `oxc-resolver@11.19.1` | MIT |
| `p-limit@3.1.0` | MIT |
| `p-locate@5.0.0` | MIT |
| `papaparse@5.5.3` | MIT |
| `parent-module@1.0.1` | MIT |
| `parse-entities@4.0.2` | MIT |
| `@types/unist@2.0.11` | MIT |
| `parse-json@8.3.0` | MIT |
| `parse5@8.0.1` | MIT |
| `path-exists@4.0.0` | MIT |
| `path-key@3.1.1` | MIT |
| `path-parse@1.0.7` | MIT |
| `pathe@2.0.3` | MIT |
| `picocolors@1.1.1` | ISC |
| `picomatch@4.0.5` | MIT |
| `pluralize@8.0.0` | MIT |
| `possible-typed-array-names@1.1.0` | MIT |
| `postcss@8.5.23` | MIT |
| `prelude-ls@1.2.1` | MIT |
| `prettier@3.2.5` | MIT |
| `pretty-format@27.5.1` | MIT |
| `ansi-styles@5.2.0` | MIT |
| `prismjs@1.30.0` | MIT |
| `prop-types@15.8.1` | MIT |
| `react-is@16.13.1` | MIT |
| `property-information@7.2.0` | MIT |
| `prosemirror-model@1.25.12` | MIT |
| `prosemirror-state@1.4.4` | MIT |
| `prosemirror-transform@1.12.2` | MIT |
| `prosemirror-view@1.42.3` | MIT |
| `punycode@2.3.1` | MIT |
| `queue-microtask@1.2.3` | MIT |
| `react@19.2.8` | MIT |
| `react-copy-to-clipboard@5.1.1` | MIT |
| `react-dom@19.2.8` | MIT |
| `react-error-boundary@6.1.6` | MIT |
| `react-hook-form@7.82.0` | MIT |
| `react-hotkeys-hook@5.3.3` | MIT |
| `react-intersection-observer@11.0.1` | MIT |
| `react-is@17.0.2` | MIT |
| `react-json-view-lite@2.5.0` | MIT |
| `react-markdown@9.1.0` | MIT |
| `react-reconciler@0.33.0` | MIT |
| `react-redux@9.3.0` | MIT |
| `react-resizable-panels@4.14.1` | MIT |
| `react-syntax-highlighter@15.6.6` | MIT |
| `recharts@3.9.2` | MIT |
| `redent@3.0.0` | MIT |
| `redux@5.0.1` | MIT |
| `redux-thunk@3.1.0` | MIT |
| `reflect.getprototypeof@1.0.10` | MIT |
| `refractor@3.6.0` | MIT |
| `character-entities@1.2.4` | MIT |
| `character-entities-legacy@1.1.4` | MIT |
| `character-reference-invalid@1.1.4` | MIT |
| `is-alphabetical@1.0.4` | MIT |
| `is-alphanumerical@1.0.4` | MIT |
| `is-decimal@1.0.4` | MIT |
| `is-hexadecimal@1.0.4` | MIT |
| `parse-entities@2.0.0` | MIT |
| `regexp.prototype.flags@1.5.4` | MIT |
| `remark-gfm@4.0.1` | MIT |
| `remark-parse@11.0.0` | MIT |
| `remark-rehype@11.1.2` | MIT |
| `remark-stringify@11.0.0` | MIT |
| `require-from-string@2.0.2` | MIT |
| `requireindex@1.2.0` | MIT |
| `reselect@5.2.0` | MIT |
| `resolve@2.0.0-next.6` | MIT |
| `resolve-from@4.0.0` | MIT |
| `resolve-pkg-maps@1.0.0` | MIT |
| `reusify@1.1.0` | MIT |
| `rollup@4.61.1` | MIT |
| `run-parallel@1.2.0` | MIT |
| `safe-array-concat@1.1.4` | MIT |
| `safe-push-apply@1.0.0` | MIT |
| `safe-regex-test@1.1.0` | MIT |
| `saxes@6.0.0` | ISC |
| `scheduler@0.27.0` | MIT |
| `semver@7.8.5` | ISC |
| `set-function-length@1.2.2` | MIT |
| `set-function-name@2.0.2` | MIT |
| `set-proto@1.0.0` | MIT |
| `sharp@0.35.5` | Apache-2.0 |
| `shebang-command@2.0.0` | MIT |
| `shebang-regex@3.0.0` | MIT |
| `side-channel@1.1.0` | MIT |
| `side-channel-list@1.0.1` | MIT |
| `side-channel-map@1.0.1` | MIT |
| `side-channel-weakmap@1.0.2` | MIT |
| `siginfo@2.0.0` | ISC |
| `sirv@3.0.2` | MIT |
| `smol-toml@1.9.0` | BSD-3-Clause |
| `sonner@2.0.8` | MIT |
| `source-map-js@1.2.2` | BSD-3-Clause |
| `space-separated-tokens@2.0.2` | MIT |
| `stable-hash@0.0.5` | MIT |
| `stackback@0.0.2` | MIT |
| `std-env@4.2.0` | MIT |
| `stop-iteration-iterator@1.1.0` | MIT |
| `string.prototype.includes@2.0.1` | MIT |
| `string.prototype.matchall@4.0.12` | MIT |
| `string.prototype.repeat@1.0.0` | MIT |
| `string.prototype.trim@1.2.10` | MIT |
| `string.prototype.trimend@1.0.9` | MIT |
| `string.prototype.trimstart@1.0.8` | MIT |
| `stringify-entities@4.0.4` | MIT |
| `strip-bom@3.0.0` | MIT |
| `strip-indent@3.0.0` | MIT |
| `strip-json-comments@3.1.1` | MIT |
| `style-to-js@1.1.21` | MIT |
| `style-to-object@1.0.14` | MIT |
| `styled-jsx@5.1.6` | MIT |
| `supports-color@7.2.0` | MIT |
| `supports-preserve-symlinks-flag@1.0.0` | MIT |
| `symbol-tree@3.2.4` | MIT |
| `tailwind-merge@3.4.0` | MIT |
| `tailwindcss@4.3.2` | MIT |
| `tapable@2.3.3` | MIT |
| `tiny-invariant@1.3.3` | MIT |
| `tinybench@2.9.0` | MIT |
| `tinyexec@1.3.1` | MIT |
| `tinyglobby@0.2.16` | MIT |
| `tinyrainbow@3.1.1` | MIT |
| `tldts@7.0.30` | MIT |
| `tldts-core@7.0.30` | MIT |
| `to-regex-range@5.0.1` | MIT |
| `toggle-selection@1.0.6` | MIT |
| `totalist@3.0.1` | MIT |
| `tough-cookie@6.0.1` | BSD-3-Clause |
| `tr46@6.0.0` | MIT |
| `trim-lines@3.0.1` | MIT |
| `trough@2.2.0` | MIT |
| `ts-algebra@2.0.0` | MIT |
| `ts-api-utils@2.5.0` | MIT |
| `tsconfig-paths@3.15.0` | MIT |
| `tslib@2.8.1` | 0BSD |
| `tw-animate-css@1.4.0` | MIT |
| `type-check@0.4.0` | MIT |
| `type-fest@4.41.0` | (MIT OR CC0-1.0) |
| `typed-array-buffer@1.0.3` | MIT |
| `typed-array-byte-length@1.0.3` | MIT |
| `typed-array-byte-offset@1.0.4` | MIT |
| `typed-array-length@1.0.7` | MIT |
| `typescript@5.9.3` | Apache-2.0 |
| `typescript-eslint@8.60.1` | MIT |
| `unbox-primitive@1.1.0` | MIT |
| `undici-types@6.21.0` | MIT |
| `unified@11.0.5` | MIT |
| `unist-util-is@6.0.1` | MIT |
| `unist-util-position@5.0.0` | MIT |
| `unist-util-stringify-position@4.0.0` | MIT |
| `unist-util-visit@5.1.0` | MIT |
| `unist-util-visit-parents@6.0.2` | MIT |
| `unrs-resolver@1.11.1` | MIT |
| `update-browserslist-db@1.3.2` | MIT |
| `uri-js@4.4.1` | BSD-2-Clause |
| `uri-js-replace@1.0.1` | MIT |
| `use-sync-external-store@1.6.0` | MIT |
| `usehooks-ts@3.1.1` | MIT |
| `uuid@14.0.0` | MIT |
| `vfile@6.0.3` | MIT |
| `vfile-message@4.0.3` | MIT |
| `victory-vendor@37.3.6` | MIT AND ISC |
| `vite@7.3.7` | MIT |
| `fsevents@2.3.3` | MIT |
| `vitest@4.1.12` | MIT |
| `w3c-xmlserializer@5.0.0` | MIT |
| `walk-up-path@4.0.0` | ISC |
| `webidl-conversions@8.0.1` | BSD-2-Clause |
| `whatwg-mimetype@4.0.0` | MIT |
| `whatwg-url@15.1.0` | MIT |
| `which@2.0.2` | ISC |
| `which-boxed-primitive@1.1.1` | MIT |
| `which-builtin-type@1.2.1` | MIT |
| `which-collection@1.0.2` | MIT |
| `which-typed-array@1.1.20` | MIT |
| `why-is-node-running@2.3.0` | MIT |
| `word-wrap@1.2.5` | MIT |
| `ws@8.21.0` | MIT |
| `xml-name-validator@5.0.0` | Apache-2.0 |
| `xmlchars@2.2.0` | MIT |
| `xtend@4.0.2` | MIT |
| `yallist@3.1.1` | ISC |
| `yaml-ast-parser@0.0.43` | Apache-2.0 |
| `yargs-parser@21.1.1` | ISC |
| `yocto-queue@0.1.0` | MIT |
| `zod@4.6.6` | MIT |
| `zod-validation-error@4.0.2` | MIT |
| `zwitch@2.0.4` | MIT |
