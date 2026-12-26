# Hugo MCP

[最新 Release](https://github.com/Demon0524/hugo-mcp/releases/latest) · [工具合同](docs/tools.md) · [使用教程](docs/tutorial.md) · [设计说明](docs/design.md) · [验证报告](docs/verification.md) · [更新记录](CHANGELOG.md)

> Hugo 是其各自权利人的商标。本项目是独立的第三方 MCP 适配器，与 Hugo 官方没有隶属、授权或背书关系。

一个面向 Hugo 文件站点的轻量 MCP HTTP 服务。它直接读写 content/posts/ 下的 Markdown 和 Page Bundle，不引入数据库，也不提供 CMS 后台。AI 客户端通过 MCP 调用文章和媒体工具，服务负责校验、写文件、生成备份、记录审计并按需执行 Hugo 构建。

Git 操作不属于本服务。需要提交到 GitHub 时，由 MCP 客户端另外调用 GitHub MCP 或 GitHub Actions；Hugo MCP 不保存 GitHub 凭据。

## 能做什么

服务提供 JSON-RPC MCP 端点，以下三个路径等价：/、/mcp、/index.php/action/agent-mcp。只接受 POST，请求必须带 Authorization: Bearer <token>。

| 工具 | 用途 | 关键参数 |
| --- | --- | --- |
| hugo_list_posts | 分页列出文章 | status、query、limit、offset |
| hugo_get_post | 读取 front matter、正文和 revision | slug |
| hugo_create_draft | 创建草稿（默认 Page Bundle） | title、request_id，可选 slug、content、categories、tags、bundle |
| hugo_update_draft | 更新未发布的草稿 | slug、expected_revision、request_id，以及要修改的字段 |
| hugo_create_revision | 为已发布文章新建私有修订，可从同一篇文章的快照恢复 | slug、expected_revision、request_id，可选 restore_from 与编辑字段 |
| hugo_list_revisions | 查询修订和快照元数据 | slug，可选 limit、offset |
| hugo_get_revision | 读取修订或快照 | slug、revision_id |
| hugo_update_revision | 修改私有修订 | slug、revision_id、expected_revision、expected_edit_revision、request_id 与编辑字段 |
| hugo_publish_revision | 发布指定修订并构建 | slug、revision_id、expected_revision、expected_edit_revision、request_id |
| hugo_get_operation | 查询写操作状态 | request_id |
| hugo_list_pending_operations | 列出待恢复操作 | 无 |
| hugo_publish_post | 发布草稿并构建 Hugo | slug、expected_revision、request_id |
| hugo_unpublish_post | 撤回为草稿并构建 Hugo | slug、expected_revision、request_id |
| hugo_delete_post | 软删除文章并构建 Hugo | slug、expected_revision、request_id |
| hugo_migrate_post_bundle | 将旧的 flat Markdown 迁移为 Page Bundle | slug、expected_revision、request_id |
| hugo_upload_media | 上传图片并返回相对 Markdown 引用 | post_slug、mime_type、data_base64、request_id |
| hugo_list_media | 列出文章 Page Bundle 中的媒体 | post_slug |
| hugo_delete_media | 软删除媒体并构建 Hugo | post_slug、filename、expected_revision、request_id |
| hugo_batch_posts | 预览或执行一批文章发布、撤回、软删除 | items，默认 dry_run=true；执行时需 request_id |
| hugo_build | 按当前源码执行一次 Hugo 构建 | 无 |

本服务不包含后台 UI、评论管理、全文搜索、Git 提交或 GitHub 账号管理。媒体上传目前只支持 JPEG、PNG、WebP、GIF，不抓取远程 URL。

## 推荐调用流程

文章修改使用乐观锁，避免 AI 覆盖别人刚刚修改的内容：

1. 调用 hugo_list_posts 或 hugo_get_post，取得目标文章的 revision。
2. 调用 hugo_create_draft 或 hugo_update_draft。每次新操作使用唯一的 request_id；重试必须保留原工具、全部参数和 ID，已完成时返回原结果，未完成时恢复原操作。
3. 检查返回内容，确认标题、分类、标签和正文。
4. 如果文章需要截图，调用 hugo_upload_media，把返回的相对 Markdown 引用插入正文。
5. 调用 hugo_publish_post，并传入刚才返回的最新 revision。
6. 如需同步代码仓库，再由客户端调用 GitHub MCP 提交 Hugo 源码和 Page Bundle 媒体。

如果 revision 已变化，服务会拒绝写入；重新读取文章后再提交，不要绕过检查。

**编辑已发布文章**时，使用 `hugo_create_revision`、`hugo_get_revision`、`hugo_update_revision` 和 `hugo_publish_revision`。前两项写操作（创建与修改）只保存私有修订。发布需同时匹配文章和修订的最新指纹，并在替换前记录已发布版本的快照。普通草稿更新、普通发布和批量发布都会拒绝已发布文章。详情见[修订和快照](docs/tutorial.md#修订和快照)。

新文章指定的 slug 必须匹配 `^[a-z0-9][a-z0-9-]{0,120}$`。未传 slug 时由标题生成。历史文章的查询支持与实际文件或 front matter 完全一致的标识，允许英文字母、数字、连字符、下划线，最多 255 个字符。文章列表通过 `legacy_slug` 标记不满足新建规则的标识。写入只支持扁平 YAML，数组用单行 JSON，避免嵌套、重复字段及多行值。

批量发布、撤回和删除使用 `hugo_batch_posts`：显式列出最多 50 篇不同文章的 `action`、`slug` 和 `expected_revision`，先用默认的 `dry_run: true` 检查计划，再传 `dry_run: false` 与新的 `request_id` 执行。所有项目在写入前校验，完成源码变更后统一构建一次；首次建立输出清单时可能额外构建一次。预览不是锁定，执行时仍会重新校验 revision。

首次需要构建的源码变更会先私下构建当前源码，为已有公开文件建立输出清单，不修改 `public/`；基线构建失败时源码保持不变。显式调用 `hugo_build` 则会发布当前非草稿内容，不是只读初始化。后续正式构建按清单同步输出并清理不再生成的分页、聚合页、Feed 和媒体。未被清单管理且未在新构建中生成的文件不会删除；建立清单后被外部修改的旧生成文件会保留并返回警告。首次清单采用匹配路径的现有文件哈希，无法识别此前的手工修改，也无法识别当前源码不再生成的历史残留；此类内容仍需人工审查。

构建或文件操作失败可能留下待恢复操作，不代表自动回滚。可用 `hugo_get_operation` 或 `hugo_list_pending_operations` 只读查询。使用完全相同的请求重试，服务会根据持久化计划继续执行；期间可以读取内容，但其他源码写入和独立的 `hugo_build` 会被阻止。详见[恢复与并发约束](docs/design.md#幂等与恢复)。构建成功只表示服务所在文件系统的输出已更新，不代表远程站点已经上线。

## JSON-RPC 示例

查询工具：

~~~http
POST /mcp
Authorization: Bearer <token>
Content-Type: application/json

{"jsonrpc":"2.0","id":1,"method":"tools/list"}
~~~

列出已发布文章：

~~~json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "hugo_list_posts",
    "arguments": {"status": "publish", "limit": 20, "offset": 0}
  }
}
~~~

创建草稿：

~~~json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "hugo_create_draft",
    "arguments": {
      "title": "文章标题",
      "slug": "article-title",
      "content": "正文内容",
      "categories": ["技术笔记"],
      "tags": ["Hugo"],
      "request_id": "draft-20260920-001"
    }
  }
}
~~~

## Docker 部署

宿主机需要 Docker Compose、Hugo 可执行文件和一个 Hugo 站点目录。路径必须使用宿主机绝对路径，并且运行数据不要放在 Git 仓库内：

~~~bash
cp .env.example .env
$EDITOR .env
mkdir -p /srv/hugo-mcp
chmod 700 /srv/hugo-mcp
docker compose up -d --build
~~~

.env 至少设置：

~~~dotenv
HUGO_SITE_ROOT_HOST=/srv/hugo/site
HUGO_MCP_DATA_ROOT_HOST=/srv/hugo-mcp
HUGO_BIN_HOST=/usr/local/bin/hugo
HUGO_MCP_BIND_ADDRESS=127.0.0.1
HUGO_MCP_PORT=8095
HUGO_MCP_MEDIA_MAX_BYTES=5242880
~~~

HUGO_SITE_ROOT_HOST 中必须存在 hugo.toml 和 content/。新建文章默认使用 `content/posts/<slug>/index.md` Page Bundle；现有的 `content/posts/<slug>.md` 仍然兼容，可通过 `hugo_migrate_post_bundle` 逐篇迁移。HUGO_MCP_DATA_ROOT_HOST 用于保存 token、备份、审计日志、幂等与恢复记录、输出清单和软删除回收站，必须持久化且不应与其他站点共用。首次启动会自动生成 token，可在宿主机读取：

~~~bash
sudo cat /srv/hugo-mcp/token
~~~

Compose 默认只监听回环地址。需要让其他机器访问时，应通过 HTTPS 反向代理，并在代理层做访问控制；不要直接把 8095 暴露到公网。

## MCP 客户端配置

以支持远程 HTTP MCP 的客户端为例：

~~~toml
[mcp_servers.hugo]
url = "https://example.com/mcp"
bearer_token_env = "HUGO_MCP_TOKEN"
~~~

先调用 initialize，再调用 tools/list。如果使用公开的兼容入口，也可以把 URL 改成 /index.php/action/agent-mcp。

## 数据与安全

- 文章只允许落在规范化后的 content/posts/ 目录，拒绝路径越界和非法 slug；新文章默认使用 Page Bundle。
- 媒体只允许落在所属 Page Bundle 目录，拒绝跨文章写入、非法文件名和错误文件签名。
- 写入使用临时文件加原子替换；更新、发布、撤回、删除前会生成备份。
- 删除是软删除，Markdown 会先移动到私有回收站，不会立即销毁。
- 源码写操作记录审计 JSONL，并要求 request_id；新记录绑定工具与参数，不能把旧 ID 用于不同操作。旧版本的结果记录仍可回放，但无法追溯绑定原始参数。
- 批量操作会预先校验全部项目，但不是跨文件事务；I/O 失败后的部分变更通过原请求恢复，不自动回滚。
- 构建结果逐文件同步，不保证整个站点一次原子切换。单进程锁不覆盖外部编辑器或其他服务实例，必须协调外部写入。
- 默认请求体上限为 8 MiB，单个媒体文件默认最大 5 MiB，每个来源地址每分钟最多 30 次请求。
- .env、token、备份、审计日志、幂等与恢复记录、输出清单和回收站都不应提交到 Git。

## 开发检查

~~~bash
python -m compileall -q server.py output_build.py scripts tests
python -m unittest discover -s tests -v
python scripts/generate_tools_docs.py
docker compose config
~~~

当前正式版为 v0.3.0。各版本的变更见 [GitHub Releases](https://github.com/Demon0524/hugo-mcp/releases)。

## 贡献与发布边界

本项目采用 MIT License，欢迎通过 Issue、Fork 和 Pull Request 改进通用的 Hugo MCP 能力。贡献范围包括工具合同、文件安全、媒体管理、测试、文档和容器部署；请不要提交私人博客文章、真实站点内容、Token、备份、审计日志或生产环境配置。

所有改动先经过 GitHub Actions 检查，再通过 Pull Request 合并到 `main`。仓库检查不连接用户站点；部署方式由使用者自行决定。安全问题请遵循 [安全报告流程](SECURITY.md)，不要在公开 Issue 中披露可利用细节。

完整流程见 [CONTRIBUTING.md](CONTRIBUTING.md)。
