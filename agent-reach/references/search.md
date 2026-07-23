# 搜索工具

## Tavily 网页搜索

网页搜索调用 Pi 提供的 `tavily_search` 工具。

### 使用场景

| 场景 | 工具 |
|-----|------|
| 通用网页搜索 | `tavily_search` |
| GitHub 仓库和代码搜索 | `gh search`，详见 `dev.md` |

### 调用规则

- 根据问题构造具体查询词，避免只提交宽泛关键词
- 需要交叉验证时使用不同查询词进行多次搜索
- 网页正文读取使用 Jina Reader，详见 `web.md`
