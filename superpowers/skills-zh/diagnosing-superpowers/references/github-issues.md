# GitHub issue

`gh` 已安装并已认证时就用它；它负责认证、速率限制和 JSON。
没有的话，退回到用 curl 调用公共 API，
再退回到一条让你伙伴自己打开的 URL。

## 搜索

```bash
gh search issues --repo obra/superpowers --limit 10 "<terms>" \
  --json number,state,title --jq '.[] | "\(.number)\t\(.state)\t\(.title)"'
```

没有 `gh` 时（未认证，每分钟 10 次请求）：

```bash
curl -s -H "Accept: application/vnd.github+json" \
  "https://api.github.com/search/issues?q=repo:obra/superpowers+is:issue+<url-encoded terms>&per_page=10" \
  | jq -r '.items[] | "\(.number)\t\(.state)\t\(.title)"'
```

没有 curl 时，交给你的伙伴这条链接：`https://github.com/obra/superpowers/issues?q=<terms>`。

## 提交

把填好的 `templates/issue.md` 写到工作区，并展示确切的文本。
获得批准之后：

```bash
gh issue create --repo obra/superpowers --title "<title>" --body-file <path> \
  --label bug --label automated-issue-report
```

当报告者没有推送权限时，GitHub 会悄无声息地丢弃标签，所以标签只对协作者生效；
模板的页脚仍然会把这份 issue 标记为由技能提交。
`gh` 不能附加文件：issue 创建之后，
把这个包的路径给你的伙伴，让他们通过浏览器附加。

没有 `gh` 时，交给你的伙伴一条基于 `bug_report.md` 模板的预填链接，
它对任何报告者都会打上 `bug` 标签：

```
https://github.com/obra/superpowers/issues/new?template=bug_report.md&title=<url-encoded title>&body=<url-encoded body>
```

GitHub 会拒绝超过大约 8,000 个字符的 URL；超过了，就只发送带标题的链接，
并告诉你的伙伴从文件里粘贴正文。
