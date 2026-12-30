# Version 1.0.15 发行说明

**Web Core（HTMLCore）1.0.15 · tag `V1015`**

## 分资产更新策略

- 清单之取：leaf-update.json 不带 Accept 才回 application/json，带 octet-stream 反被重定向成 HTML
- APK 之取：APK 相反，必须带 Accept: application/octet-stream 才回完整包体
- 策略之分：两类资产各按其道，移动端升级链路自此稳定

---

# Version 1.0.15 Release Note

**HTMLCore 1.0.15 · tag `V1015`** — Per-asset update strategy

- Manifest: leaf-update.json returns application/json only without an Accept header; octet-stream redirects it to an HTML page
- APK: the opposite — Accept: application/octet-stream is required to receive the full binary
- Separate paths: treating the two assets by their own rules stabilizes the mobile upgrade flow

*「一叶落地，一念生根。」*
