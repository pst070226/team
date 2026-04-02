# AI PR Review 配置指南

## 功能说明

每次 PR 提交时，自动调用你的 AI API 进行代码审查，检查：
- ✅ 是否使用 CSS 变量（禁止硬编码颜色）
- ✅ 是否从 JSON 读取数据（禁止硬编码内容）
- ✅ 是否使用 scoped 样式隔离
- ✅ 是否有响应式设计
- ✅ 是否只修改了允许的文件

---

## 配置步骤

### 1. 在 GitHub 仓库中添加 Secrets

打开：https://github.com/xingzihai/teamverse/settings/secrets/actions

添加以下两个 Secrets：

| Secret 名称 | 值 | 说明 |
|-------------|-----|------|
| `GLM_API_KEY` | 你的 API Key | 如 `your-api-key-here` |
| `GLM_API_ENDPOINT` | API 地址 | 如 `https://open.bigmodel.cn/api/paas/v4/chat/completions` |

---

### 2. GLM API 配置示例

如果你使用智谱 GLM：

```
GLM_API_ENDPOINT: https://open.bigmodel.cn/api/paas/v4/chat/completions
GLM_API_KEY: 你的智谱 API Key
```

如果你使用其他 API（如 OpenAI 兼容格式）：

```
GLM_API_ENDPOINT: https://your-api-endpoint/v1/chat/completions
GLM_API_KEY: your-api-key
```

---

### 3. 推送更新到 GitHub

```bash
cd D:\autoclaw_workspace\team-website
git add .
git commit -m "添加 AI PR 审查工作流"
git push
```

---

## 工作原理

```
PR 提交 → GitHub Action 触发
           ↓
      获取 PR 变更文件列表
           ↓
      获取变更内容（git diff）
           ↓
      调用你的 AI API
           ↓
      在 PR 中发布审查报告
```

---

## 审查报告示例

```markdown
## 🤖 AI 代码审查报告

### ✅ 通过项
- 样式使用了 scoped 隔离
- 数据从 members.json 读取

### ⚠️ 需要注意
- Line 15: 发现硬编码颜色 `#ffffff`，建议使用 `var(--color-bg)`
- 缺少移动端响应式断点

### 📋 建议
请检查 CSS 变量使用规范，参考 README.md。
```

---

## 自定义审查规则

编辑 `.github/workflows/ai-pr-review.yml` 中的 `system` 提示词：

```yaml
"content": "你是一个代码审查专家。请审查以下代码变更，检查：
1. 你的自定义规则 1
2. 你的自定义规则 2
...
"
```

---

## 注意事项

- API 调用有费用，请注意额度
- 变更内容超过 500 行会截断（避免 API 超限）
- 每次推送新提交都会触发审查