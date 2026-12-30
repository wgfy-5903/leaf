# Version 1.0.10 发行说明

**Web Core（HTMLCore）1.0.10 · tag `V1010`**

## 移动端更新改走 API 资产

- 取包之稳：APK 下载改走 GitHub API 资产接口，绕开偶发被代理掐断的直链
- Accept 之别：APK 必须带 application/octet-stream 才回包体，清单与 APK 分资产处理

---

# Version 1.0.10 Release Note

**HTMLCore 1.0.10 · tag `V1010`** — Mobile updates switch to the API asset endpoint

- Steadier downloads: APK fetches now use the GitHub API asset endpoint instead of direct links occasionally cut off by proxies
- Per-asset Accept: APK requires Accept: application/octet-stream to return the binary, while manifests and APKs are handled separately

*「一叶落地，一念生根。」*
