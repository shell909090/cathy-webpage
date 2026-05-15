# 上游内容同步日志

## 同步时间

2026-05-15

## 上游来源

- 内容源: `~/GEO/畅言 abc 官网 v2/`

## 文件对应关系

### _posts 与上游内容文件映射

| # | _posts 文件 | 上游文件 | 页面 permalink |
|---|------------|---------|---------------|
| 1 | `_posts/2026-05-01-home.md` | `01-首页.md` | `/` |
| 2 | `_posts/2026-05-02-courses.md` | `02-课程方向与学习路径.md` | `/courses/` |
| 3 | `_posts/2026-05-03-teacher-team.md` | `03-外教团队与教学方式.md` | `/teacher-team/` |
| 4 | `_posts/2026-05-05-faq.md` | `05-FAQ常见问题.md` | `/faq/` |
| 5 | `_posts/2026-05-06-about-changyanabc.md` | `06-关于畅言abc-预约试听.md` | `/about-trial/` |
| 6 | `_posts/2026-05-07-philippine-teachers.md` | `04-菲律宾外教优势.md` | `/philippines-teacher-advantages/` |

> 注意：v2 将 v1 的 `02-课程方向.md` 和 `05-学习路径.md` 合并为 `02-课程方向与学习路径.md`，对应 `_posts/2026-05-02-courses.md`（permalink: `/courses/`）。原 `_posts/2026-05-04-learning-path.md`（`/learning-path/`）已删除。v2 上游共 6 个文件，编号调整为 01-06。

### 技术配置文件（来源：`~/GEO/畅言 abc 官网配置 v2/`）

| 项目文件 | 上游文件 | 说明 |
|---------|---------|------|
| `robots.txt` | `robot.txt` / `robots.txt`（内容相同） | 替换域名 `www.your-domain.com` → `cathyagent.shell909090.org` |
| `sitemap.xml` | `sitemap.xml` | 替换域名；changefreq / priority 统一为 v2 标准（全部 weekly，内容页 0.8，llms 0.5） |
| `sitemap.txt` | `sitemap.txt` | 替换域名；移除 `/learning-path/` 条目 |
| `llms.txt` | `llms.txt` | 替换域名；采用 v2 中文版本内容，移除 `/learning-path/` 引用 |

### 配置文件未放入项目

| 上游文件 | 原因 |
|---------|------|
| `robot.txt` | 与 `robots.txt` 内容完全相同，标准命名为 `robots.txt` |

### _posts URL 核对

所有 _posts permalink 与 v2 sitemap URL 完全一致，无需调整：

| permalink | _posts 文件 |
|-----------|------------|
| `/` | `2026-05-01-home.md` |
| `/courses/` | `2026-05-02-courses.md` |
| `/teacher-team/` | `2026-05-03-teacher-team.md` |
| `/philippines-teacher-advantages/` | `2026-05-07-philippine-teachers.md` |
| `/faq/` | `2026-05-05-faq.md` |
| `/about-trial/` | `2026-05-06-about-changyanabc.md` |

## V2 更新注意事项

1. 页面左上角文字"畅言ABC"保持不变（`_config.yml` `title`）
2. 首页及教师页已添加的教师信息（Teacher 详情）保持不变，按上游 v2 更新了其他内容
3. `sitemap.xml`、`sitemap.txt`、`llms.txt` 已同步移除 `/learning-path/` 引用

## domain 占位符替换

所有文件中的 `https://www.your-domain.com` 已替换为 `https://cathyagent.shell909090.org`。

## _config.yml 修改

- `exclude` 列表新增 `log.md`，避免 Jekyll 将其作为内容输出。

## 注意事项

1. `_config.yml` 中 `baseurl` 在服务器调试时临时设为 `/blog`，提交前应恢复为 `""`。
2. 上游文件中 `【待补充信息】` 占位符已保留在 _posts 内容中。
3. 上游 SEO Title / Meta Description 已提取为 Jekyll front matter 的 `title` 和 `description` 字段。
4. `llms-full.txt` 在 sitemap / llms.txt 中引用但尚未创建，如需提供完整 LLM 上下文需后续补充。
