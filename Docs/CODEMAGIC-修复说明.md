# Codemagic / XcodeGen 构建说明

## 本包调整

- 保留 XcodeGen 支持的 `sources: - path: 目录` 写法。
- Scheme 的 `build.targets` 只列出需要参与普通构建的 App 与 Broadcast Extension；测试目标通过 `test.targets` 声明。
- 生成步骤会先打印 Codemagic 实际使用的 `project.yml`，再检查所有 source 路径，最后执行 `xcodegen generate --spec ...`。
- 删除生成命令中非必要的 `--project` 参数，避免输出目录参数造成歧义。

## 如果仍然出现 `Decoding failed at \"path\": Nothing found`

请保存 Codemagic 的完整日志，特别是 `Exact project spec` 与 `Validate every source path` 部分。若预检成功而 XcodeGen 仍报错，日志可以确认 XcodeGen 读取的确切文件内容；不要只反复修改路径格式。

## 验证边界

此包已在当前环境完成 YAML 解析、source 目录存在性检查及 ZIP 完整性检查。当前环境没有 macOS/Xcode/XcodeGen，无法在此处执行真实的 XcodeGen 生成或 iOS 编译。
