# Version 1.0.16 发行说明

**Web Core（HTMLCore）1.0.16 · tag `V1016`**

## 移动端更新多源回退与诊断 + CDN 清单避开 7 天缓存

- 多源之退：DownloadManager STATUS_FAILED 后自动切换下一地址，下载超时 180s/120s、API 请求 15s→60s
- 诊断之明：移动端更新失败输出可读诊断，不再只剩一个沉默的报错
- 缓存之避：CDN 清单改走 tag 路径，绕开 jsDelivr @tag 永久快照与 7 天缓存陷阱

---

# Version 1.0.16 Release Note

**HTMLCore 1.0.16 · tag `V1016`** — 移动端更新多源回退与诊断 + CDN 清单避开 7 天缓存

*「一叶落地，一念生根。」*
