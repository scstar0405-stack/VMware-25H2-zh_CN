# VMware Workstation 26.5.0（26H2）简体中文语言包

## 使用方法（请先阅读）

适用版本：**VMware Workstation 26.5.0 build-25993741（26H2，x64）**。本包是社区制作的 `zh_CN` 语言资源，不是 VMware 官方安装包；替换前请先关闭 VMware Workstation、虚拟机以及 `vmware-*` 相关进程。

1. **备份原有文件。** 以管理员身份打开 PowerShell，先备份现有的 `H:\VMware\messages\zh_CN\`（若不存在，跳过备份并新建目录）：

   ```powershell
   $zh = 'H:\VMware\messages\zh_CN'
   if (Test-Path $zh) {
       Copy-Item $zh "$zh.backup-$(Get-Date -Format yyyyMMdd-HHmmss)" -Recurse
   } else {
       New-Item -ItemType Directory -Path $zh | Out-Null
   }
   ```

2. **使用正确的目录名。** 语言目录必须是：

   ```text
   H:\VMware\messages\zh_CN\
   ```

   目录名是 `zh_CN`（下划线），**不要写成 `zh-CN`、`zh-cn` 或其它变体**。

3. **复制三个语言文件。** 将本包中的以下三个文件复制到 `H:\VMware\messages\zh_CN\`，若存在同名文件请确认替换：

   - `vmware.vmsg`
   - `vmui-zh_CN.dll`
   - `vmappsdk-zh_CN.dll`

4. **设置语言。** 关闭 VMware Workstation 后，在 `%APPDATA%\VMware\preferences.ini` 中加入或修改：

   ```ini
   pref.locale = "zh_CN"
   ```

   也可以使用启动参数：`"H:\VMware\x64\vmware.exe" --locale zh_CN`。若已配置 `pref.locale`，正常启动即可。

5. **验证与回退。** 启动 Workstation 后检查菜单、对话框等界面是否显示中文。若启动异常，关闭程序，将第 1 步备份的 `zh_CN.backup-*` 目录恢复为 `zh_CN`（或删除新增文件后恢复原文件）即可回退。

> 说明：为完成资源汉化，`vmui-zh_CN.dll` 与 `vmappsdk-zh_CN.dll` 已重新构建并移除原有 Authenticode 签名，Windows 可能显示 SmartScreen/文件保护提示。请只在可信来源取得本包并先备份。文件名中的 `VMware-25H2-zh_CN` 是发布仓库/压缩包名称；本包实际对应的程序版本为 VMware Workstation **26.5.0 build-25993741（26H2）**。

## 汉化与修订概况

- 词条基数为 **7,055** 条：6,796 条已确认英文源，91 条依据可复核重复证据补齐，168 条缺少可靠英文源，保留 `[待补齐]`，未回译或猜译。
- 已合并 7 批 GPT 审查建议，并按 Key 应用了 9 条术语统一/确认项（8 条替换、1 条保留 Intel "VMX Unrestricted Guest"）；清理了全部 32 条记录中的 U+200B 零宽字符。
- 覆盖 `vmware.vmsg` 以及 `vmui-zh_CN.dll` 的菜单、对话框和资源文本；`vmappsdk-zh_CN.dll` 的本地化菜单、对话框与字符串表；图标、位图、PNG 等静态资源保持原样。

## 校验概况

- `vmware.vmsg`：7,055 个唯一 Key，UTF-8 无 BOM、CRLF；55/55 项自动校验通过，占位符、转义序列和零宽字符检查通过；168 条 `[待补齐]` 保留。
- `vmui-zh_CN.dll`：21/21 项自动校验通过，原生 Windows 资源探针通过；PE32+ x64 资源结构保持。
- `vmappsdk-zh_CN.dll`：17/17 项自动校验通过，原生 Windows 资源探针 2912/2912 通过。
- 已知限制：168 条 `[待补齐]` 条目在界面中会按原样显示该标记；未做全部界面的逐项目视验收。

## 文件校验（SHA-256）

| 文件 | 大小（bytes） | SHA-256 |
|---|---:|---|
| `vmware.vmsg` | 571,068 | `9e893164834658458a399bee68c7f340221733f657d98d17ead46bfc8b22dd5a` |
| `vmui-zh_CN.dll` | 161,792 | `57422d733814f789e2277dbab0150ede993490267af8c1670232649f17e3e876` |
| `vmappsdk-zh_CN.dll` | 13,081,600 | `9439e5adf2fd59d1bafb9a6e09df28f9cd01b7fab4dfb58a98b724db6b32b2bc` |
