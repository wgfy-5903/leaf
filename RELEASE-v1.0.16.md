# Version 1.0.16 发行说明

**Web Core（HTMLCore）1.0.16 · tag `V1016`**

## 移动端更新多源回退与诊断 + CDN 清单避开 7 天缓存

- 多源之退：DownloadManager STATUS_FAILED 后自动切换下一地址，下载超时 180s/120s、API 请求 15s→60s
- 诊断之明：移动端更新失败输出可读诊断，不再只剩一个沉默的报错
- 缓存之避：CDN 清单改走 tag 路径，绕开 jsDelivr @tag 永久快照与 7 天缓存陷阱

---

# Version 1.0.16 Release Note

**HTMLCore 1.0.16 · tag `V1016`** — Mobile multi-source fallback & diagnostics + CDN cache avoidance

- Multi-source fallback: on DownloadManager STATUS_FAILED the next mirror is queued automatically; download timeouts 180s/120s, API requests 15s→60s
- Readable diagnostics: mobile update failures now explain themselves instead of failing silently
- Cache escape: the CDN manifest moved to a tag path to avoid jsDelivr's immutable @tag snapshot and 7-day cache

*「一叶落地，一念生根。」*
