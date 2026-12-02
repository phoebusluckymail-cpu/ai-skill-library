# ai-skill-library

> 把重复出现的判断写成 **Skill**，让下一次不用重新想。
> 本仓库是**方法论与索引**：讲清楚 Skill 怎么设计、哪些能公开、代码分别在哪里。

## 为什么要把工作流做成 Skill

同样的三件事，做第十次的时候还在重新想，就是浪费：

1. 这个任务的**触发条件**是什么（什么时候该做）
2. **步骤**是什么（先做什么、后做什么）
3. **什么时候该停**（边界在哪、什么情况不能做）

把它们写下来，换个人也能跑出一样的结果——这就是 Skill 的价值，和它有没有代码无关。

## Skill 的四段结构

```
触发条件 → 执行步骤 → 判断标准 → 边界与失败处理
```

| 段落 | 必须写清什么 | 漏了会怎样 |
|---|---|---|
| **触发条件** | 什么情况下用这个 Skill | 该用的时候想不起来，不该用的时候乱用 |
| **执行步骤** | 具体动作、顺序、输入输出 | 换个人跑出来结果不一样 |
| **判断标准** | 什么算完成、什么算好 | 做完了也不知道做得对不对 |
| **边界与失败处理** | 什么不能做、失败了怎么办 | 出事的时候没有兜底 |

**最容易漏的是第四段**，但它恰恰是最值钱的——写边界的人，是真正踩过坑的人。

## 本仓库收录的 14 个自建 Skill

完整清单见 [`docs/skill-inventory.md`](docs/skill-inventory.md)。

按用途分四类：

| 类别 | Skill | 说明 |
|---|---|---|
| **数据采集** | `amazon-sp-api`、`amazon-frontend-scrape`、`sellersprite-*`、`sif-data`、`google-trends` | 从官方 API、页面、第三方工具拿数据 |
| **数据处理** | `amazon-pool-upload`、`mysql-amazonadvt`、`mysql-prod-aidata`、`sellersprite-db-panel` | 清洗、映射、入库、出面板 |
| **运行保障** | `sellersprite-captcha-*`、`windows-vm-automation` | 验证码值守、无人值守部署 |
| **通用工具** | `session-history-search` | 历史会话检索 |

## 哪些 Skill 可以公开

不是所有 Skill 都能开源。判断标准三条：

| 标准 | 不能公开的 | 处理 |
|---|---|---|
| **是不是你写的** | 第三方官方 Skill 包（如紫鸟的 12 个） | 不收录 |
| **有没有逆向商业接口 / 绕风控** | 卖家精灵系列（接口逆向 + 验证码自动提交） | 只私有，公开只讲方法 |
| **有没有公司内部结构** | `mysql-*`（内部库表结构 + 凭证） | 脱敏或不开源 |

**已公开的仓库**（代码在各自仓库，本仓库只索引）：

- [amazon-market-data-kit](https://github.com/phoebusluckymail-cpu/amazon-market-data-kit) — SP-API 聚合 + 前台补齐 + 竞品池导出
- [google-trends-scraper](https://github.com/phoebusluckymail-cpu/google-trends-scraper) — 免 API 的 Google Trends 客户端
- [dsh-session-search](https://github.com/phoebusluckymail-cpu/dsh-session-search) — 历史会话检索
- [windows-vm-automation](https://github.com/phoebusluckymail-cpu/windows-vm-automation) — 远程 Windows 无人值守部署

## 一条判断标准

> **一个好 Skill，换一个不认识的人执行，能得到一样的结果。**
>
> 20 行 markdown 和 500 行脚本都可能是好 Skill；达不到这条，都是坏的。

## License

MIT
