# dsh-plugins

DeepSeek Harness（DSH）插件 monorepo：一个控制论内核、一个技能创作门禁插件。均为 ESM，随 DSH 的 profile bundle 机制加载。

## 插件一览

| 目录 | npm 包 | 版本 | 作用 |
|---|---|---|---|
| `dsh-cybernetics/` | `@boomzzzzzz/dsh-cybernetics` | 0.3.1 | 控制论内核 v5：逻辑告警状态机（《工程控制论》§17）+ 工具可靠性 λ/MTBF/置信区间（§19）+ 跨会话汇总（§21） |
| `dsh-skill-authoring/` | `@boomzzzzzz/dsh-skill-authoring` | 0.2.2 | skill 创建与审计：9 项质量门禁的四环工具 + `SKILL.md` 写入门禁钩子 |

## 安装

两件事：加依赖，再把包名写进 profile 的 `dsh.profile.bundles`。

```bash
dsh plugin --profile web add @boomzzzzzz/dsh-cybernetics
dsh plugin --profile web add @boomzzzzzz/dsh-skill-authoring
```

然后编辑 `$DSH_HOME/profiles/web/package.json`，在 `dsh.profile.bundles` 数组里追加对应包名，重启：

```bash
dsh web
```

HMR 会回滚 `ctx.tools.register` 的副作用，**新装插件必须重启进程**才会注册工具。Web 插件市场里安装是等价的，会一并改好 `bundles`。

## dsh-cybernetics —— 控制论内核 v5

把 agent 的工具调用当**离散 0/1 序列**，不是有运动方程的受控对象：

| 层 | 文件 | 章节 | 做什么 |
|---|---|---|---|
| 逻辑控制 | `logic.mjs` | §17 | 连续失败 ≥3 报警、连续成功 ≥4 解除的显式状态机；确定性故障阈值降为 2、致命立即报；一次事件段只注入一条 |
| 可靠性 | `reliability.mjs` | §19 | 每工具 λ̂、95% Wilson 区间、MTBF、故障分类（暂态/确定性/可纠正/取消/致命/未归类）、重试预算下的可恢复上限、浪费重试计数 |
| 汇总 | `cybernetics_rollup` | §21 | 跨会话读 NDJSON，按时间窗汇总会话/调用/λ/故障构成/告警/最慢工具 |
| 自检 | `verify-on-stop` | §19 | 本 turn 有写入但无回读时，在 turn 边界提醒 |
| 宿主能力 | `cybernetics_sandbox_mode` | — | 切换会话文件沙箱；提权走宿主审批门 |

工具：`cybernetics_status`（本会话逻辑态 + 跨会话可靠性）、`cybernetics_snap`（写快照事件）、`cybernetics_rollup`（跨会话汇总）、`cybernetics_check`（工具可用性自检）、`cybernetics_sandbox_mode`。

理论依据、与已删除机制（EMA/档位机/稳定阀/healthScore 等）的对照见 [dsh-cybernetics/README.md](dsh-cybernetics/README.md)。

## dsh-skill-authoring —— 技能创作门禁

准则来源 vibe-coding-cn 的 9 项质量门禁，插件负责执行。四环工具：

1. `skill_check_name(name)` —— 名称正则校验
2. `skill_mece_check(name, description)` —— 与现有技能的互斥重叠 + 领域覆盖矩阵
3. `skill_audit(path)` —— 按 9 项门禁审计现有 `SKILL.md`，输出 ✓/✗ 表
4. `skill_scaffold(name, description)` —— 生成合格骨架（含 `references/index.md`）

钩子 `skill-write-guard`：`write`/`edit` 目标落在 skills 根的 `<name>/SKILL.md` 时自动预检，不合格返回警告（不拦截写入）。

## 测试

```bash
for f in dsh-cybernetics/test/*.test.mjs; do node --test "$f"; done   # 37 项纯函数测试
node dsh-cybernetics/test/smoke.integration.mjs                        # 集成冒烟（需 dsh-tools 已软链）
```

`smoke.integration.mjs` 用最小假 ctx 验证 5 个工具注册、pre-execute/result 钩子、告警注入、汇总与日志落盘。

## 发布

CI 工作流 [.github/workflows/publish.yml](.github/workflows/publish.yml) 手动触发（`workflow_dispatch`），走 npm trusted publishing（OIDC），需在 npm 包设置里绑定本仓库与工作流。输入 `all` 或单个目录名，逐目录执行 `npm publish --provenance --access public`。

本地手动发布：

```bash
cd dsh-cybernetics && npm publish --access public
```

发版规矩：改代码必须 bump `version`，同一版本不能重复发布；破坏性改动走 major。

## 仓库边界

- 两个插件都在本仓库内，各自 `package.json` 的 `repository.directory` 指回子目录。
- `dsh-subagent-pi/` 是**独立仓库**（origin `boomzikazita/dsh-subagent-pi`），物理上放在本目录下便于本地联调，**不并入本 monorepo 的提交**。
- 2026-10-31 删除过 6 个重复的独立插件仓库（内容已并入本仓库），记录见 [ARCHIVE-NOTES.md](ARCHIVE-NOTES.md)。