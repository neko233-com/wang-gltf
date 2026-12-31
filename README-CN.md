# wang-gltf

[English](README.md) | 简体中文

材质同时保留基础 PBR、法线强度 `NormalScale`、遮蔽强度 `OcclusionStrength`、自发光倍率 `EmissiveStrength` 和无光照标记 `Unlit`。三个强度默认值均为 1。`ExtensionsJson` 保留扩展对象，`ExtrasJson` 保留自定义 JSON 值，缺失时返回空字符串。调用端按自己的材质约定校验和解释附加数据。

纯 Wang 实现的 glTF 2.0 JSON 资源加载器：

- `Parse(text) -> Document`：资源头/版本门禁，scenes、nodes（矩阵/TRS）、meshes/primitives/attributes、accessors（min/max/sparse 标志）、bufferViews、buffers、PBR materials、textures/images/samplers、animations（samplers/channels）、skins 和 cameras。
- `DecodeDataUri(uri) -> UriData`：base64 data URI（仅 `base64`；拒绝百分号编码 URI）。
- `DecodeAccessor(doc, buffers, index) -> AccessorData`：按小端序解码 byte/ubyte/short/ushort/uint/float 分量、byteStride、归一化整数、SCALAR/VEC*/MAT*，并执行 sparse 替换（有无基础 bufferView 均支持，严格递增索引校验、归一化 sparse 值）。畸形或越界的 sparse 布局返回明确错误（`invalid_sparse`、`bad_sparse_index`、`bad_sparse_count` 等）。
- `ParseGlb(data) -> Glb`：GLB 2.0 容器（文件头、带填充/NUL 裁剪的 JSON chunk、可选 BIN chunk、4 字节对齐和边界检查）。
- `ResolveBuffer(doc, index, glbBin, externalBytes)` / `ResolveBuffers(doc, glbBin, external)`：解析 data URI、GLB BIN chunk 与宿主提供的外部 buffer，并检查 byteLength。
- `ReadIndices` 用于无符号 SCALAR 三角形/线段索引。
- `LocalMatrix`、`Multiply`、`WorldMatrices`：列主序 TRS/矩阵变换。

Current `DecodeAccessorBounded(doc,buffers,index,maxComponents)` checks actual buffer/view/offset/stride, sparse indices and range before materializing the owned f64 list. Default `DecodeAccessor` budget 16,777,216 components; explicit caller limit cannot exceed signed list capacity, and does not limit whole project size. Matrix columns honor 4-byte padding, GLB rejects incomplete/trailing chunks, resolved buffers copy exactly declared bytes, independent matrices/default lists are owned. Strict current stock0 compiler19f2689062bb ownership0; VM/native10/10, smoke actual, virtual huge count/offset fixtures no large model. Not full glTF extension/renderer certification.
