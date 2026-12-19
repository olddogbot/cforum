# CForum（改造版）

一个基于 Cloudflare Workers + D1 的轻量论坛。本仓库是基于上游开源项目 [adysec/CForum](https://github.com/adysec/CForum) 的改造版，保留其 Worker + D1 架构，并重做了首页、排序、点赞、评论与 MCP 能力。

> 上游项目采用 AGPL-3.0 许可证，本仓库沿用同一许可证（见 [LICENSE](LICENSE)）。

## 功能

- **融合版首页**：高密度卡片信息流（桌面 3 列、手机 2 列），文字海报式封面（标题 + 摘要，不依赖图片），右侧栏社区动态 / 最近活动 / 分类，移动端底部导航；Claude 风格皮肤（暖奶油底 `#FAF9F5`、陶土橙 `#D97757`、衬线标题、深色模式跟随系统）。
- **热度排序**：`hot = 点赞 × 10 + 评论 × 15 + 浏览 × 1`，首页默认热度优先，前三名有 TOP 排名标；也可切换最新 / 点赞 / 浏览 / 评论排序。
- **12 小时重复点赞**：同一用户每 12 小时可对同一帖再点一次，持续累积；冷却期内会提示剩余等待时间。取消点赞已移除，只累积。
- **评论与楼中楼**：支持发表评论及 `parent_id` 嵌套回复，评论数计入热度。
- **帖子与分类**：发帖（Markdown）、编辑、置顶、分类筛选、搜索、浏览量统计。
- **管理后台**：`/admin` 含统计、用户管理、分类、设置，以及 MCP 配置板块（`/admin#mcp`）。
- **MCP 服务**：`POST /mcp`（JSON-RPC 2.0，Streamable HTTP 风格），后台可创建多个访问令牌并自定义权限范围。
- 用户认证、2FA（TOTP）、Turnstile 验证码（可选）。

## MCP

工具与所需权限（每个令牌在后台单独勾选）：

| 工具 | 权限 |
| --- | --- |
| `list_posts`、`get_post`、`search_posts`、`list_categories`、`get_stats` | `read` |
| `create_post` | `post` |
| `create_comment`（支持楼中楼） | `comment` |
| `like_post`（遵守 12 小时规则） | `like` |
| `pin_post`、`create_category` | `admin` |

令牌只存哈希、明文仅创建时显示一次；写操作以令牌绑定的论坛用户身份执行。

客户端配置示例：

```json
{
  "mcpServers": {
    "cforum": {
      "type": "streamable-http",
      "url": "https://your-domain.example/mcp",
      "headers": { "Authorization": "Bearer <你的令牌>" }
    }
  }
}
```

## 部署（Cloudflare Workers + D1）

1. 创建 D1 数据库，并把 `wrangler.jsonc` 里的 `database_id` 占位符 `REPLACE_WITH_YOUR_D1_DATABASE_ID` 替换为你自己的 D1 database_id（`database_name`、`binding: cforum_db` 按需对应）。
2. 设置 JWT 密钥（至少 32 字符，走 secret，不要写进代码）：

   ```bash
   npx wrangler secret put JWT_SECRET
   ```

3. 部署：

   ```bash
   npm install
   npx wrangler deploy
   ```

   也可以在 Cloudflare Dashboard 的 Workers Builds 中连接本仓库实现 push 自动部署（生产分支 `main`，部署命令 `npx wrangler deploy`）。
4. 首次访问会自动建表并生成默认分类（General / Tech / Random）。

### 创建管理员

上游预置的种子账号已移除，不会随部署带入。注册走邮箱验证，未配置 SMTP 时请直接往 D1 插入管理员（密码为 SHA-256 十六进制哈希）：

```sql
INSERT INTO users (email, username, password, role, verified, nickname)
VALUES ('admin@local', 'admin', '<sha256(password) 的十六进制>', 'admin', 1, 'Admin');
```

可用 `printf %s '你的密码' | sha256sum` 生成哈希，再通过 `wrangler d1 execute` 或 Dashboard 的 D1 控制台执行。

## 本地运行

```bash
npm install
# 在项目根目录创建 .dev.vars，写入本地 JWT_SECRET（不要提交到 git）
echo 'JWT_SECRET=local-dev-secret-at-least-32-chars' > .dev.vars
npx wrangler dev --local --port 8787
```

本地 D1/R2 为模拟环境；注意 `wrangler.jsonc` 中 D1 的 `database_id` 需替换为你自己的，本地模拟可任意填占位值。首页静态资源在 `public/`，由 assets 绑定提供。

## 已知限制

- **SMTP 未配置时无法自助注册**：注册依赖邮箱验证邮件；配置 SMTP 后可开放注册，未配置时只能由管理员建号。
- **图片上传依赖 R2**：需在 Cloudflare 账号启用 R2 并绑定 `BUCKET`；未启用时图片上传不可用，其余功能正常。本仓库默认不保存图片，卡片封面为文字排版。
- **密码哈希为无盐 SHA-256**（上游实现），安全性有限，建议仅用于可信部署并使用独立强密码。
- 无标签系统（仅分类）；分类改名等个别上游接口存在已知问题。
- 站内无修改密码设置项，改密需直接更新 D1。

## 许可证

AGPL-3.0。上游项目：[adysec/CForum](https://github.com/adysec/CForum)，感谢原作者。
