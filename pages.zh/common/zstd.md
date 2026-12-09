# zstd

> 使用 Zstandard 压缩来压缩 / 解压文件。
> 更多信息：<https://manned.org/zstd>。

- 将一个文件压缩到一个 `.zst` 后缀的压缩文件中：

`zstd {{file}}`

- 解压缩一个文件：

`zstd --decompress {{file.zst}}`

- 将文件解压缩到标准输出（`stdout`）：

`zstd --decompress --stdout {{file.zst}}`

- 压缩文件并指定压缩级别，1 最快，19 最慢，默认级别为 3：

`zstd -{{level}} {{file}}`

- 使用更多内存（解压或压缩时）来得到更高的压缩比：

`zstd --ultra -{{level}} {{file}}`
