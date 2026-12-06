TripleBit is a single-node RDF database with a C++20 engine, CLI and optional local SPARQL HTTP service. Managed datasets support a default graph, named graphs and atomic updates across graphs.

[TripleBit v0.3.0 downloads](https://github.com/oeljeklaus-you/TripleBit/releases/tag/v0.3.0) · [Versioned user guide](https://github.com/oeljeklaus-you/TripleBit/blob/v0.3.0/docs/wiki.md) · [中文快速开始](#中文快速开始)

## Install and query

1. On Ubuntu 24.04 x86-64, get the CLI archive and SHA256SUMS from the release. Follow the [installation guide](https://github.com/oeljeklaus-you/TripleBit/blob/v0.3.0/docs/operations.md#install-and-start) for runtime dependencies, extraction and the optional Python wheel.
2. On macOS, build the v0.3.0 source using the [build instructions](https://github.com/oeljeklaus-you/TripleBit/blob/v0.3.0/CONTRIBUTING.md#build-and-test). Use `build/triplebit` in the example below.
3. From the extracted release directory, create a new dataset and run a query.

```sh
bin/triplebit dataset-create demo-db
printf '%s\n' 'INSERT DATA { GRAPH <urn:places> { <urn:beijing> <urn:name> "北京"@zh } }' |
  bin/triplebit dataset-update demo-db -
printf '%s\n' 'SELECT ?name WHERE { GRAPH <urn:places> { <urn:beijing> <urn:name> ?name } }' |
  bin/triplebit dataset-query demo-db -
```

The query returns `"北京"@zh`.

## Connect an SDK

- **Java 17+** uses `org.triplebit:triplebit-client:0.3.0`. Download the JAR and POM from the release, verify their checksums and [install them with Maven](https://github.com/oeljeklaus-you/TripleBit/blob/v0.3.0/sdk/java/README.md). The client supports typed SELECT bindings, ASK, graph results, SPARQL Update and EXPLAIN.
- **Python 3.10+** uses the release wheel and `triplebit_http.Client`. The [HTTP guide](https://github.com/oeljeklaus-you/TripleBit/blob/v0.3.0/docs/http.md) covers service startup, request formats and error handling.

The service defaults to `127.0.0.1:7878` and read-only access. Use `--dataset` with a managed dataset. Enable `--allow-update` for trusted local writers.

## Operations and reference

| Task | Documentation |
| --- | --- |
| Verify, back up, restore or upgrade a dataset | [Operations](https://github.com/oeljeklaus-you/TripleBit/blob/v0.3.0/docs/operations.md) |
| Look up CLI commands and SPARQL syntax | [CLI commands](https://github.com/oeljeklaus-you/TripleBit/blob/v0.3.0/docs/command-surface.md) · [SPARQL](https://github.com/oeljeklaus-you/TripleBit/blob/v0.3.0/docs/query-language.md) |
| Explore a graph or query for evidence | [Graph exploration](https://github.com/oeljeklaus-you/TripleBit/blob/v0.3.0/docs/graph-exploration.md) · [Retrieval](https://github.com/oeljeklaus-you/TripleBit/blob/v0.3.0/docs/retrieval.md) |
| Check tested scope and upcoming work | [v0.3 acceptance](https://github.com/oeljeklaus-you/TripleBit/blob/v0.3.0/docs/v0.3-acceptance.md) · [Roadmap](https://github.com/oeljeklaus-you/TripleBit/blob/main/docs/roadmap.md) |

## 中文快速开始

1. Ubuntu 24.04 x86-64 下载并校验 CLI 压缩包。macOS 从 v0.3.0 源码构建。[发布下载](https://github.com/oeljeklaus-you/TripleBit/releases/tag/v0.3.0)
2. 用 `dataset-create` 建库，`dataset-update` 写入命名图，`dataset-query` 查询。可以直接运行上面的示例。[中文命令手册](https://github.com/oeljeklaus-you/TripleBit/blob/v0.3.0/docs/command-surface.zh-CN.md)
3. 用 SDK 时启动本地 HTTP 服务。Java SDK 需要 JDK 17，并通过 Maven 安装发布页的 JAR 和 POM。[Java 接入示例](https://github.com/oeljeklaus-you/TripleBit/blob/v0.3.0/sdk/java/README.md)
4. 升级前执行 `dataset-backup` 和 `dataset-backup-verify`，恢复到新目录，校验数据并核对查询结果后再切换。[运维手册](https://github.com/oeljeklaus-you/TripleBit/blob/v0.3.0/docs/operations.md)

[中文路线图](https://github.com/oeljeklaus-you/TripleBit/blob/main/docs/roadmap.zh-CN.md) · [单机验收范围](https://github.com/oeljeklaus-you/TripleBit/blob/v0.3.0/docs/v0.3-acceptance.md#验收结论)