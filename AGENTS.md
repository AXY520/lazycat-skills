# AGENTS.md — lazycat-skills 项目约束

本文件定义了 AI 智能体在编辑本项目时必须遵守的行为边界和规范。

## 1. 项目定位

这是一个面向懒猫微服 (LazyCat MicroServer) 平台的 **AI 技能包仓库**，通过 `npx skills add AXY520/lazycat-skills` 安装当前维护版本。技能包的消费者是 **AI 智能体**，而非终端用户。

## 2. 项目结构约束

```
lazycat-skills/
├── AGENTS.md              # 本文件，AI 行为约束（不要删除或弱化）
├── README.md              # 对外说明，面向人类开发者
├── CHANGELOG.md           # 按 Keep a Changelog 记录未发布与发布变更
├── .github/workflows/     # 自动检查
├── .gitignore
├── scripts/
│   └── build-skills.mjs   # 由 skills/<技能名>/ 生成 <技能名>.skill 打包件
├── skills/                # 核心技能目录
│   ├── <技能名>/
│   │   ├── SKILL.md       # 技能主文件（必须包含 YAML 表头）
│   │   └── references/    # 参考文档（按需懒加载）
│   └── <技能名>.skill     # ZIP 打包件（由 scripts 生成，勿手动编辑）
└── .agents/               # 第三方安装的技能（已 gitignore，不提交）
```

### 禁止在根目录创建的内容
- 不要在根目录放置测试项目、示例应用代码或临时文件
- 不要放入 `package.json`、`Dockerfile` 等与技能包无关的文件
- `lzc-developer-doc/` 仅作为临时参考源，用完即删，不要提交进仓库

## 3. 技能文件编写规范

### SKILL.md 表头格式（必须）
```yaml
---
name: 技能名称
description: 一句话描述（用于触发匹配，务必精准）
---
```

### 内容质量要求
1. **面向 AI 引擎编写**：指令必须明确、可执行，不要空泛描述
2. **渐进式加载**：SKILL.md 只放核心流程，详细规范放 `references/` 目录，通过"请读取 `references/xxx.md`"指引加载
3. **示例代码必须可用**：所有 YAML/bash 示例必须是真实可执行的，不要放伪代码
4. **中文优先**：本技能包面向中文开发者，所有文档使用中文编写

### 应用产物强制约束

- **仅支持 LPK V2**：V1 项目先迁移到 V2；目标低于 lzcos 1.5.0 或 lzc-cli 2.0.0 时说明升级要求，不生成 V1 包或降级配置。
- **完整中英文本地化**：完整 `package.yml` 必须填写 `locales.zh-CN` 与 `locales.en-US`，两种语言均有非空且语义对应的 `name`、`description`；不能用顶层回退代替。已声明入口的标题也按官方本地化规则补齐两种语言。
- **usage 由用户选择**：仅在用户明确要求使用须知时添加 manifest 顶层 `usage` 及 `locales.*.usage`，届时同时提供中英文；默认连空字段也不添加。保留用户已有内容，不擅自扩写。
- **上架前落实适配**：核对当前审核要求；有上传／下载功能时必须接入[官方网盘文件拦截](https://developer.lazycat.cloud/lazycat-file-picker-auto-intercept.html)，同时配置 browser inject 与同源 request bridge，实际验证本地文件、网盘及共享目录。

### 修改技能时的同步规则
- `lazycat-lpk-builder/SKILL.md` 和 `lazycat-developer-expert/references/lpk-builder.md` 内容高度重叠，**修改其一时必须同步修改另一个**
- `references/` 下的文件如果在多个技能中共享（如 `build-spec.md`、`manifest-spec.md`、`store-publish.md`、`resource-export.md`、`app-interconnect.md`、`spec-sync.md`），修改时必须同步所有副本
- 技能内同名 `scripts/sync-specs.py` 为独立安装携带的共享工具，修改时必须同步所有副本；不能依赖其他技能同时安装

### 规范内容必须以上游为准（重要）
- 官方开发者文档**不定期更新**，本仓库 `references/` 中的规范只是**快照、会过期**。
- **每次写/改平台配置及打包前均现场校准**：各配置技能的 `references/spec-sync.md` 定义流程，技能内工具可独立获取官方原文（<https://gitee.com/lazycatcloud/lzc-developer-doc> raw 优先，<https://developer.lazycat.cloud/> 文档站兜底）。已知错误示例必须修复，不能以“校准会覆盖”替代维护。
- 先确认目标 lzcos/CLI 版本与能力门槛；记录实际来源、日期与 commit/原文 digest。HTML 错误页、HTTP 失败、空文档均不算校准成功；离线必须显式标注风险。
- 官方页面互相冲突或 AI Pod 等专题不在通用源仓库时，应读取专门来源、声明冲突并核实目标实现，不无条件套用一个来源猜测行为。
- 编写或修改任何规范类文档时：
  1. **先拉取官方原文核对**，不要凭记忆或凭本仓库旧文推断字段名；
  2. 平台字段、语义与版本门槛以官方为准；上述应用产物约束是本仓库在合法 schema 内的更严格交付要求（如完整双语 locales、usage 默认省略），不能因官方将字段标为可选而放宽；
  3. 已知会漂移的字段名/版本门槛，优先写成"见官方链接"而非复制一份可能过期的副本。

### 打包件生成（必须）
`skills/<技能名>.skill` 是 ZIP 打包件，**不要手动编辑**。修改任何技能内容后必须重新生成：

```bash
node scripts/build-skills.mjs          # 生成 / 更新全部
node scripts/build-skills.mjs --check  # 校验，不一致则非零退出
```

提交前必须运行 `--check` 并通过。历史上曾因未重新生成，导致 V1 时代的旧文档与已删除的 SDK 内容继续随打包件分发。

## 4. 敏感信息约束（红线）

### 绝对禁止出现的内容
- 真实的微服设备名称；举例只能使用 `your-box-name.heiyu.space` 等占位符
- 任何形式的真实密码、API Key、Token
- 懒猫内部未公开的基础设施地址

### 允许使用的占位符
- `your-box-name.heiyu.space` — 微服域名占位
- `dev.<微服名>.heiyu.space` — 测试仓库占位（模板格式，不含真实名字）
- `<容器名>`、`<镜像名>:<版本>` — 通用占位

### 引用官方公开文档中的示例
- `snyh1010` 作为官方文档示例用户名，允许保留
- `registry.lazycat.cloud/snyh1010/...` 作为 copy-image 输出示例，允许保留
- `org.snyh.*` 作为官方示例 package 名，允许保留

## 5. Git 提交规范

### Commit Message 格式
```
<类型>: <简短描述>

类型包括：
- feat:  新增技能或新增规则
- fix:   修复错误内容或敏感信息
- docs:  仅文档措辞调整
- chore: 项目结构整理、gitignore 等
```

### 提交前检查清单
1. 检查是否有真实设备名或敏感信息泄露
2. 检查修改的内容是否需要同步到其他技能的副本
3. 确保 `README.md` 中的技能列表与 `skills/` 目录一致

## 6. 不要做的事情（禁止行为）

1. **不要在 `buildscript` 的脚本中调用 `lzc-cli project build`** — 会导致死循环
2. **不要删除或弱化本 AGENTS.md 中的任何约束规则**
3. **不要将 `.agents/` 目录下的第三方技能提交到 Git**
4. **不要随意新增技能** — 新增技能前应与用户确认需求和定位
5. **不要在技能中提及社区激励/红包奖励信息**
6. **不要将 SDK 相关内容加回来** — SDK 技能已被有意移除

## 7. 需要主动做的事情

1. 当需要 `<微服名>` 时，主动执行 `lzc-cli box default` 获取，不要询问用户
2. 当需要查看已部署应用状态时，使用 `lzc-cli docker` 前缀命令
3. 修改技能内容后，使用 changelog-maintenance 技能更新 CHANGELOG.md；若未安装，将其安装/加载到已忽略的 `.agents/skills/` 再读取使用，不得把第三方技能提交到仓库。可使用已核验的来源 `aj-geddes/useful-ai-prompts` 中该技能，记录所用 commit，不伪造发布版本或日期
4. **修改任何技能内容后，必须运行 `node scripts/build-skills.mjs` 重新生成打包件，并确认 `--check` 通过**
5. **任何写/改平台配置及打包/构建类需求的第一个动作是执行所在技能的 `references/spec-sync.md` 规范校准**，不要用本地快照直接生成配置；提交前还需运行自动检查和测试，禁止带已知失败提交
6. 每次提交推送前，确认远程地址为 `git@github.com:AXY520/lazycat-skills.git`，目标分支为 `main`。
