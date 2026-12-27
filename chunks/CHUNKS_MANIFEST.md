# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，13360 字节，SHA-256 `6f789e5c5320dce541771ef65be1df8f54ae5a1279bedbab60a8e017279ac673`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 17816 个字符的 base64 串；`base64.b64decode(...)` 后应为 13360 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `f4d1ac6b1e4fe70e48f342bbee1a6d600283e1d85326ca4645ab77fa0cb57e95` | 6000 | `0a84cca13f55dbc80ea4957d74810edafc78561aecde6e570b978c9782c699ad` |
| `part02.txt` | 8000 | `0d13b519986146ff1efe2b68092410ae5024f42243a550b9a4e1dbbe26a6d68c` | 6000 | `8f0fa6d7dceb1a3c72e01d4fa4eed33a2a8a722badf8b87b9d09ea2cce3c685a` |
| `part03.txt` | 1816 | `b1b2efba73d99d62d7793904ef4b76e7485d8df90b4af3b805aaf826ba2678ce` | 1360 | `7247d44e6526e022064c8b3c866ae542a0b642c6a066b6581b7ac59fa0dabf1f` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "f4d1ac6b1e4fe70e48f342bbee1a6d600283e1d85326ca4645ab77fa0cb57e95", "decoded_bytes": 6000, "decoded_sha256": "0a84cca13f55dbc80ea4957d74810edafc78561aecde6e570b978c9782c699ad"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "0d13b519986146ff1efe2b68092410ae5024f42243a550b9a4e1dbbe26a6d68c", "decoded_bytes": 6000, "decoded_sha256": "8f0fa6d7dceb1a3c72e01d4fa4eed33a2a8a722badf8b87b9d09ea2cce3c685a"}, {"part": "part03.txt", "chars": 1816, "text_sha256": "b1b2efba73d99d62d7793904ef4b76e7485d8df90b4af3b805aaf826ba2678ce", "decoded_bytes": 1360, "decoded_sha256": "7247d44e6526e022064c8b3c866ae542a0b642c6a066b6581b7ac59fa0dabf1f"}]
```

