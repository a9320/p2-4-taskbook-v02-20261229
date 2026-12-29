# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，12290 字节，SHA-256 `98d231a2d8e56be70ae2a08493c5bacba0afe24389672c3f38974225f0349c57`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 16388 个字符的 base64 串；`base64.b64decode(...)` 后应为 12290 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `0652eccdb9217f284e34e3b61529a6f1e74f601a991dcafbd9bccccb857c95cc` | 6000 | `3d94df6c2e6c58d61cf969b24d0e00ec23e6d206d9833fa81bf4d7f43df0a8fb` |
| `part02.txt` | 8000 | `cc218fe5259481cd73be1123f168c77e3c5961b93eb8b1854dcc3893197458d1` | 6000 | `8494760fd17e2382182723e343e13a3da573dea9919a2cea08919d42acd458c7` |
| `part03.txt` | 388 | `e54593e1c6583756fcd5f96b58ff94b17302a1ecc67a6284e0cc63e7288870d8` | 290 | `f70bae27c5ae25a96cb5372eacd0eddecc68ba12f00c164ec3404e2fe0aaba5f` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "0652eccdb9217f284e34e3b61529a6f1e74f601a991dcafbd9bccccb857c95cc", "decoded_bytes": 6000, "decoded_sha256": "3d94df6c2e6c58d61cf969b24d0e00ec23e6d206d9833fa81bf4d7f43df0a8fb"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "cc218fe5259481cd73be1123f168c77e3c5961b93eb8b1854dcc3893197458d1", "decoded_bytes": 6000, "decoded_sha256": "8494760fd17e2382182723e343e13a3da573dea9919a2cea08919d42acd458c7"}, {"part": "part03.txt", "chars": 388, "text_sha256": "e54593e1c6583756fcd5f96b58ff94b17302a1ecc67a6284e0cc63e7288870d8", "decoded_bytes": 290, "decoded_sha256": "f70bae27c5ae25a96cb5372eacd0eddecc68ba12f00c164ec3404e2fe0aaba5f"}]
```

