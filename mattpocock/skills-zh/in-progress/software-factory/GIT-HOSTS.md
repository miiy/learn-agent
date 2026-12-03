# Git 托管平台

> 调研于 2026-10，不保证是最新的。用它来了解大概情况，然后自己去调研当前的可选项：产品、价格、限制和 beta 状态变化很快。

## 各种类型

### 一体化平台

与工单跟踪器、充当编排器的 CI 系统以及托管 runner 捆绑在一起的 Git 托管平台，它们全部共享一条事件流和一套权限模型。一个产品就填上了 Git 托管平台、工单跟踪器、编排器和 runner，它的 CI 运行页面往往还覆盖了可观测性平台。每一个 PR、评审、标签和检查事件既是 webhook 又是原生触发，所以这一类型的触发目录最丰富。

**何时选它**：工厂从小做起、代码已经放在那里，或者用户想要一张账单、一个登录。这就是 [SKILL.md](SKILL.md) 中“全部放在 GitHub 上”的设计。这些厂商还发布它们自己的 agent，这些 agent 要么与用户的运行竞争，要么作为一个槽位并入其中。

- [GitHub](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)：默认选择；Issues、Actions、Apps，以及最大的集成生态。
- [GitLab](https://about.gitlab.com/pricing/)：issue、merge request、CI/CD 和 runner 集于一个产品，SaaS 或自行管理。

### 套件型 Git 托管平台

作为一个更大套件中的一个模块出售的 Git 托管平台，工单跟踪器是它的兄弟产品（Jira、Azure Boards），靠链接和 webhook 连接在一起。跟踪器的事件经由第二条流到达，所以编排器要把两个事件源连接起来。

**何时选它**：组织已经在运行这套件，它的人员常驻在 Jira 或 Azure Boards 里。工厂就把那个跟踪器继承下来作为自己的人类接口。

- [Bitbucket Cloud](https://support.atlassian.com/bitbucket-cloud/docs/api-request-limits/)：Atlassian 的 Git 托管平台，与 Jira 和 Bitbucket Pipelines 配对。
- [Azure DevOps（Azure Repos）](https://learn.microsoft.com/en-us/azure/devops/integrate/concepts/rate-limits)：Repos、Boards、Pipelines 和 Entra 身份同在一个组织中，所以它能填上全部四个槽位。
- [AWS CodeCommit](https://aws.amazon.com/blogs/devops/aws-codecommit-returns-to-general-availability/)：一个带 IAM 身份的裸 Git 托管平台；要给它配上外部的跟踪器和 CI。

### 自托管的 Git 托管平台

用户在自己的基础设施上运行的 Git 托管平台，常常与编排器和 runner 在同一网络里并排放着。速率限制由运维者自己设定，所以上限就是硬件。它所填上的每个槽位，升级、备份和正常运行时间都归用户负责。

**何时选它**：代码必须留在本地机房或物理隔离的环境里，用户想要零席位成本，或者 SaaS 的 API 预算卡住了一个繁忙的工厂。Forgejo 和 Gitea 适合小团队，并捆绑了 issue 加与 GitHub Actions 兼容的 CI；GitLab self-managed 和 GitHub Enterprise Server 适合组织，并保留它们的 Apps 和服务账号。

- [Forgejo](https://forgejo.org/2026-10-release-v17-0/)：社区治理，轻量，带 Forgejo Actions。
- [Gitea](https://about.gitea.com/)：轻量，带 Gitea Actions；也提供托管版。
- [GitLab self-managed](https://about.gitlab.com/install/) 和 [GitHub Enterprise Server](https://docs.github.com/en/enterprise-server@latest)：跑在用户自己基础设施上的完整平台。

### 评审优先与去中心化的 Git 托管平台

评审模式偏离“分支加 PR”形态的 Git 托管平台：带投票标签的逐 commit 补丁集，或者跨用户自运行节点联邦化的仓库。大多数工厂工具都假定有 PR，所以要做好多写一些胶水的准备。在 Gerrit 中，自动化检查运行用 bot 账号投 `Verified` 票，由人投 `Code-Review` 票。

**何时选它**：用户的团队已经用这种方式评审，或者更看重联邦化而不是生态。

- [Gerrit](https://www.gerritcodereview.com/)：带标签投票的补丁集评审；Android 和 Chromium 采用的模式。
- [Tangled](https://blog.tangled.org/ci/)：基于 AT Protocol 的 git 托管，带堆叠 PR 和它自己的 CI runner。

### 原生支持 agent 的 Git 托管平台

围绕“agent 是主要作者”这一前提构建的新一代 Git 托管平台：高提交吞吐、用服务端读取取代克隆、按 agent 归属。整个类型都还早（截至 2026-10），所以关卡和速率限制可能没有公开：要问厂商。

**何时选它**：工厂针对一个大仓库运行许多并发运行，而克隆时间或 API 限制成了主要瓶颈。先在单个仓库的一个镜像上试点，把 GitHub 留作退路。

- [Cursor Origin](https://cursor.com/origin)：出自 Graphite 团队，带 GitHub 同步，以及带签名的 PR、评审和推送 webhook。
- [GitLab next-gen SCM](https://about.gitlab.com/blog/gitlab-next-gen-scm/)：重建的 GitLab 后端，带免克隆的 agent API。

### 供运行使用的 Git 存储

以千计创建的、无界面、API 优先的 git 仓库：有分支、提交和 diff，没有 PR、评审或关卡。它们填上半个槽位，使用为每次运行铸造的、限定于单个仓库的短命 token。

**何时选它**：运行需要廉价的、每次运行一份的草稿仓库或 fork（每张工单一个 fork、某个 agent 的工作状态），而 PR 最终仍落在上面几种类型里的某个完整 Git 托管平台上。

- [Cloudflare Artifacts](https://www.cloudflare.com/product/artifacts/)：跑在 Workers 上的 git 兼容存储；每个任务 fork 一个基线。
- [Pierre code.storage](https://code.storage/docs)：白标 git API，带临时分支。

## 进一步调研

让每个候选对照这些问题：

1. **触发**：哪些事件（PR 打开、推送、评审提交、标签添加、检查结束）以 webhook 的形式到达编排器，投递是否带签名？
2. **身份**：一次运行能以专门的 bot 或应用身份行事吗？这能让运行可归属，让自动化评审运行可以批准由另一个身份创作的 PR，并决定运行自己的推送是否会触发下一次运行。
3. **关卡**：必需的检查、必需的批准和分支保护，在用户的套餐和仓库可见性下是否可用，bot 能否列入绕过名单？
4. **速率限制**：每个 runner 上的每次运行共享多少 API 预算，按什么单位计算（安装、token、用户、工作区），以及它如何扩展？
5. **填上的槽位**：同一个产品覆盖了工单跟踪器、编排器、runner 和可观测性平台中的哪几个？

到一手资料里找答案：REST API 和 webhook 参考文档、速率限制页、定价与套餐对比页、访问 token 或应用文档，以及变更日志或发布说明。

最容易过时的：beta 和预览状态（原生支持 agent 和 git 存储这两个类型整体）、速率限制数字、哪个套餐解锁关卡，以及收购、关停和重新开放之后的可用性。例如截至 2026-10，AWS CodeCommit 已重新向新客户开放，而 Bitbucket Data Center 只以与 Cloud 捆绑的混合许可证形式出售。

## 经久不衰的坑

在设计依赖它们之前，先核实每一条是否依然成立。

- **GitHub 的 `GITHUB_TOKEN` 会终结链条。** 由内置 Actions token 引起的事件不会启动新的工作流运行（`workflow_dispatch` 和 `repository_dispatch` 除外），所以用它的运行一推送，就悄无声息地止住了下一次运行。从第一天起就给运行一个 GitHub App 身份。
- **关卡常常藏在付费套餐后面。** 截至 2026-10，私有仓库上的 GitHub 规则集需要 Pro、Team 或 Enterprise，GitLab 的批准规则需要 Premium，强制执行的 Bitbucket 合并检查需要 Premium。
- **速率限制按身份计算，而 bot 的类型会改变它。** 截至 2026-10，一个 GitHub App 安装获得每小时 5,000 次请求，而 `GITHUB_TOKEN` 是 1,000 次；Bitbucket 的用户 token 维持在基础速率，而访问 token 可以扩展；Azure DevOps 会随 bot 访问级别的提高而调高它的预算。
- **套件型跟踪器意味着两条事件流。** 编排器要自己把 Git 托管平台和工单跟踪器的事件连接起来。
