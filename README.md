# wang-gltf

glTF 2.0 JSON resource loader in pure Wang:

- `Parse(text) -> Document`: asset header/version gate, scenes, nodes (matrix/TRS), meshes/primitives/attributes, accessors (min/max/sparse flag), bufferViews, buffers, PBR materials, textures/images/samplers, animations (samplers/channels), skins and cameras.
- `DecodeDataUri(uri) -> UriData`: base64 data URIs (`base64` only; percent-encoded URIs rejected).
- `DecodeAccessor(doc, buffers, index) -> AccessorData`: little-endian component decode for byte/ubyte/short/ushort/uint/float, byteStride, normalized integers, SCALAR/VEC*/MAT*; sparse accessors return `sparse_unsupported`.
- `ReadIndices` for unsigned SCALAR triangle/line indices.
- `LocalMatrix`, `Multiply`, `WorldMatrices`: column-major TRS/matrix transforms.

Host loads external buffer URIs (and `.glb` BIN chunks) and passes byte buffers in `doc.Buffers` order. No file/network I/O, no `.glb` container parser yet.
