# Version 1.0.14 发行说明

**Web Core（HTMLCore）1.0.14 · tag `V1014`**

## 移动端更新清单改走直链并加 JSON 校验

- 清单之直：移动端更新清单改走直链，并加 JSON 结构校验，避免把 HTML 错误页当清单吞下
- 失败之明：清单异常时给出明确失败信息，不再默默停在旧版

---

# Version 1.0.14 Release Note

**HTMLCore 1.0.14 · tag `V1014`** — Mobile manifest via direct link with JSON validation

- Direct manifest: mobile update checks now fetch the manifest by direct link and validate its JSON structure, so an HTML error page is never mistaken for a manifest
- Clear failure: invalid manifests report an explicit error instead of silently staying on the old build

*「一叶落地，一念生根。」*
