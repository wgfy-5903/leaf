# Version 1.0.11 发行说明

**Web Core（HTMLCore）1.0.11 · tag `V1011`**

## 应用版本行可点击检查更新 + 友好超时提示

- 点击之愈：修 triggerLeafUpdate 为 bind() 局部函数致全局 onclick 静默失败的顽疾，提升到 window 即通
- 等待之柔：网络超时给出友好提示，不再让人对着无反应的按钮发愣

---

# Version 1.0.11 Release Note

**HTMLCore 1.0.11 · tag `V1011`** — Clickable app-version row with friendly timeout feedback

- Click fixed: triggerLeafUpdate was local to bind(), making the global onclick fail silently; hoisting it to window restores the action
- Gentler waiting: network timeouts now show a readable message instead of leaving an unresponsive button

*「一叶落地，一念生根。」*
