# wang-gltf

[English](README.md) | 简体中文

纯 Wang 实现的 glTF 2.0 JSON 资源加载器：

- `Parse(text) -> Document`：资源头/版本门禁，scenes、nodes（矩阵/TRS）、meshes/primitives/attributes、accessors（min/max/sparse 标志）、bufferViews、buffers、PBR materials、textures/images/samplers、animations（samplers/channels）、skins 和 cameras。
- `DecodeDataUri(uri) -> UriData`：base64 data URI（仅 `base64`；拒绝百分号编码 URI）。
- `DecodeAccessor(doc, buffers, index) -> AccessorData`：按小端序解码 byte/ubyte/short/ushort/uint/float 分量、byteStride、归一化整数、SCALAR/VEC*/MAT*，并执行 sparse 替换（有无基础 bufferView 均支持，严格递增索引校验、归一化 sparse 值）。畸形或越界的 sparse 布局返回明确错误（`invalid_sparse`、`bad_sparse_index`、`bad_sparse_count` 等）。
- `ParseGlb(data) -> Glb`：GLB 2.0 容器（文件头、带填充/NUL 裁剪的 JSON chunk、可选 BIN chunk、4 字节对齐和边界检查）。
- `ResolveBuffer(doc, index, glbBin, externalBytes)` / `ResolveBuffers(doc, glbBin, external)`：解析 data URI、GLB BIN chunk 与宿主提供的外部 buffer，并检查 byteLength。
- `ReadIndices` 用于无符号 SCALAR 三角形/线段索引。
- `LocalMatrix`、`Multiply`、`WorldMatrices`：列主序 TRS/矩阵变换。
