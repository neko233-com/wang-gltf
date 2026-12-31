# wang-gltf

English | [简体中文](README-CN.md)

glTF 2.0 JSON resource loader in pure Wang:

- `Parse(text) -> Document`: asset header/version gate, scenes, nodes (matrix/TRS), meshes/primitives/attributes, accessors (min/max/sparse flag), bufferViews, buffers, PBR materials, textures/images/samplers, animations (samplers/channels), skins and cameras.
- `DecodeDataUri(uri) -> UriData`: base64 data URIs (`base64` only; percent-encoded URIs rejected).
- `DecodeAccessor(doc, buffers, index) -> AccessorData`: little-endian component decode for byte/ubyte/short/ushort/uint/float, byteStride, normalized integers, SCALAR/VEC*/MAT*, plus sparse substitution (with or without a base bufferView, strictly increasing index validation, normalized sparse values). Malformed or out-of-range sparse layouts return explicit errors (`invalid_sparse`, `bad_sparse_index`, `bad_sparse_count`, etc.).
- `ParseGlb(data) -> Glb`: GLB 2.0 container (header, JSON chunk with padding/NUL trim, optional BIN chunk, 4-byte alignment and bounds checks).
- `ResolveBuffer(doc, index, glbBin, externalBytes)` / `ResolveBuffers(doc, glbBin, external)`: data URI, GLB BIN chunk and host-supplied external buffer resolution with byteLength checks.
- `ReadIndices` for unsigned SCALAR triangle/line indices.
- `LocalMatrix`, `Multiply`, `WorldMatrices`: column-major TRS/matrix transforms.

Materials expose `NormalScale`, `OcclusionStrength` and `EmissiveStrength` (defaults 1), and `Unlit` for an object-valued `KHR_materials_unlit`. Missing texture indices disable the corresponding scale or strength. Out-of-range occlusion and negative emission strengths use defaults. `ExtensionsJson` retains an extension object and `ExtrasJson` retains any JSON value as owned serialized text. An absent payload gives an empty string. Consumers can read stylized material settings without losing the PBR fallback. Consumers validate their own extension semantics.

Host loads external buffer URIs and passes byte buffers by index to `ResolveBuffers`. No file/network I/O.

Current `DecodeAccessorBounded(doc,buffers,index,maxComponents)` checks actual buffer/view/offset/stride, sparse indices and range before materializing the owned f64 list. Default `DecodeAccessor` budget 16,777,216 components; explicit caller limit cannot exceed signed list capacity, and does not limit whole project size. Matrix columns honor 4-byte padding, GLB rejects incomplete/trailing chunks, resolved buffers copy exactly declared bytes, independent matrices/default lists are owned. Strict current stock0 compiler19f2689062bb ownership0; VM/native10/10, smoke actual, virtual huge count/offset fixtures no large model. Not full glTF extension/renderer certification.
