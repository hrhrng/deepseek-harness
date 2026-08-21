# Agent Note: 将 dsh 应用视为 profile 平台 peer

Status: implemented

[English](2026-08-18-profile-dsh-platform-peer.md) | 中文

## 问题

dsh profile 安装树外插件包，而运行中的 `dsh` 应用及其内置包闭包位于 profile 的 pnpm 依赖图之外，仍由应用安装提供。插件可以继续把 `@deepseek-ai/dsh` 声明为 peer，使 standalone npm 安装得到一套完整 Host；但同一个包安装进 profile 时，pnpm 会把该 peer 报为缺失。若按 warning 提示把它安装进 profile，就会制造第二套 Host。

## 决策

[profile 与 bundle 架构](../architecture/2026-08-05-profile-plugin-bundles.zh.md)将 `@deepseek-ai/dsh` 视为每个 profile workspace 的外部平台 peer。新 profile 通过 app-boot 模板直接在 `peerDependencyRules.ignoreMissing` 中列出它。`dsh plugin` 在把操作转发给 pnpm 之前，会解析既有 workspace、校验相关字段、把 Host 包合并到既有忽略 peer 列表，并调用 pnpm 的 project config writer 持久化合并后的对象。pnpm 对 YAML document 的更新会保留 profile 自己的注释和无关设置。

该规则只把应用包的缺失视为预期。树外插件仍保留 required `@deepseek-ai/dsh` peer，因此 standalone npm 安装仍会选择一套版本兼容的完整 Host，而不是若干零散的 dsh 内部包。

## 验证

built CLI E2E 会安装一个打包 bundle，其打包后的 runtime 依赖要求 dsh peer。测试从一个带有其他 ignored peer 和注释的旧 profile workspace 开始，验证安装不再输出 Host peer 缺失 warning，并且迁移保留两个既有内容。app-boot profile 测试则固定新 workspace 默认包含该规则。

## 曾考虑的替代方案

**把每个插件的 dsh peer 改为 optional。** 不采用，因为 npm 将不再为 standalone 入口安装完整 Host，也不再执行声明的 Host 版本范围约束。

**在每个 profile 中安装 `@deepseek-ai/dsh`。** 不采用，因为 profile 将拥有第二套应用，并可能从不同于挂载它的进程版本中解析内部包。

**在插件包中声明 pnpm peer 规则。** 不采用，因为 pnpm 从 workspace root 读取 `peerDependencyRules`；依赖包的 manifest 不能配置安装器所在的 workspace。

**让 plugin 命令屏蔽 pnpm warning。** 不采用，因为 reporter 级别的屏蔽也会隐藏其他确实缺失或不兼容的 peer。

## 后果

既有 profile 会在下一次 plugin 命令时执行一次幂等的 workspace 配置更新；配置写入失败会终止用户请求的操作。pnpm 不再建议向 profile 安装另一套 dsh 应用，而其他 peer warning 仍然可见。由于 Host 位于 pnpm 依赖图之外，pnpm 无法在 profile 安装阶段把其版本与插件声明的范围比较；运行时兼容性仍由应用与插件负责。
