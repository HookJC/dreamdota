# 工作区修复与可编译性恢复说明

记录日期：2026-12-08
目标：把 `D:\Code\github\dreamdota`（DreamDota 3 / DreamWarcraft）从残缺工作区恢复为**可编译状态**，并在 Visual Studio 2019 下完成全量构建验证。

## 一、构建环境

| 项 | 值 |
| --- | --- |
| 操作系统 | Windows（x64） |
| IDE | Visual Studio 2019 Community |
| MSVC | 14.29.30133 |
| 平台工具集 | `v142`（原为 `v140`） |
| 目标平台 | `Win32`（x86，仅此一个平台） |
| 构建配置 | `Debug`（解决方案共 13 个配置，本次验证 Debug） |
| 字符集 | 主工程 `MultiByte`，`DreamAuth2` 为 `Unicode` |
| MSBuild | `C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\MSBuild\Current\Bin\MSBuild.exe` |

## 二、工作区残缺与恢复

排查时发现 5 个文件被**外部进程**删除或截断（同一时间有 `devenv.exe` 打开本解决方案，`git status` 从 `M` 变为 `D`）。这 5 个文件内容本身没有本地改动，全部用 `git checkout --` 从 HEAD 原样取回，未做任何改写：

| 文件 | 原状态 | HEAD 大小 |
| --- | --- | --- |
| `DreamWarcraft/Foundation.cpp` | 被删除 | — |
| `DreamWarcraft/Foundation.h` | 被删除 | — |
| `DreamWarcraft/Offsets.cpp` | 被删除 | — |
| `DreamWarcraft/Offsets.h` | 被截断 | 4279 B（残缺时仅 181 B，生成宏块被清空） |
| `DreamWarcraft/Build Tools/GenerateOffsets.py` | 被删除 | — |

> 教训：在 VS 打开解决方案的同时做批量文件操作，容易被 IDE 的自动保存/清理干扰，需先确认 `git status` 稳定。

## 三、为通过编译所做的修改

### 1. 平台工具集升级 `v140` → `v142`

涉及 10 个工程文件：`DreamAuth2`、`DreamInstaller`、`DreamProtect`、`DreamWarcraft`、`MHLoader`、`MHModule`、`SimpleUI`、`json-c`、`lualib`、`packer` 的 `.vcxproj`。

这是原仓库在 VS2019 下打开时自动完成的迁移，属于**有意义的有效改动，保留不回退**。

### 2. 补齐缺失的标准库头文件

| 文件 | 改动 | 修复的错误 |
| --- | --- | --- |
| `DreamAuth2/stdafx.h` | 增加 `<string>` `<algorithm>` `<setjmp.h>` `<cstdio>` | 首批 303 个 `"string": 不是 "std" 的成员`；`Injection.cpp` 的 `jmp_buf` / `setjmp` / `longjmp` 未声明 |
| `DreamWarcraft/stdafx.h` | 增加 `<string>` `<algorithm>` `<cstdio>` | 剩余 57 个同类错误；`InfoPanelRow.h` 的 `std::map<std::string, ...>` |

根因是原工程依赖 PCH 里隐式带入的头文件，新版 STL 不再隐式包含。

### 3. 放大 PCH 堆上限

`DreamWarcraft/DreamWarcraft.vcxproj`：14 个 `ClCompile` 块统一加入

```xml
<AdditionalOptions>/Zm1000 %(AdditionalOptions)</AdditionalOptions>
```

修复 74 个 `C3859 未能创建 PCH 的虚拟内存` + `C1076 达到内部堆限制`。原因是预编译头过大（`JassNativesImpl.impl.inc` 单文件约 250 KB 的 native 声明）。

### 4. 修正并行构建的目录依赖

`DreamAuth2/post_build.cmd`：在 `cd %ROOT_PATH%` 之后补一行

```bat
IF NOT EXIST "../LastBuildOutput/" mkdir "../LastBuildOutput/"
```

修复 `MSB3073`：拷贝产物到 `../LastBuildOutput/` 时该目录还不存在（并行构建下由 `DreamWarcraft` 工程才创建）。

### 5. 补上 Debug 版缺失的符号

`MHModule/ObjectHookManager.cpp`：在 `#ifdef _DEBUG` 分支下提供本地 `RTTIClassNameGet` 实现（取 `RTTICompleteObjectLocator` 偏移 `0xC` 的类名指针，与原 `DreamWarcraft/Tools.cpp` 的写法一致）。

修复 `MHModule` 链接错误 `?RTTIClassNameGet@@YAPBDPAX@Z` 未解析——原实现只编在 `DreamWarcraft` 工程里，`MHModule` 在 Debug 下引用却未链接。

### 6. 修正资源脚本的硬编码路径

`MHLoader/MHLoader.rc`：图标路径由原作者机器上的绝对路径 `P:\Work\DreamWarcraft\DreamAuth2\images\dd3.ico` 改为相对路径 `..\DreamInstaller\dd3.ico`。

> 注意：该文件是 **UTF-16LE + BOM**，读写必须按原编码处理，否则会整文件损坏。

### 7. 从 Debug 构建中摘除 DreamInstaller

`DreamWarcraft.sln`：删除 `DreamInstaller` 的 5 条 Debug 构建映射（`.Debug|Win32.Build.0`、`.Debug DreamDota|Win32.Build.0`、`.Debug DreamWar3|Win32.Build.0`、`.Debug GLeague|Win32.Build.0`、`.DreamDota BetaD|Win32.Build.0`），**Release 侧映射全部保留**。

原因：该工程的资源脚本要把 `../LastBuildOutput/!Release/` 下 11 个 payload 打包进安装包，而仓库里根本没有 `libcurl.dll`、`ZLibWrap.dll` 等二进制（只有 `Library/lib/libzmq.dll`），Debug 构建必然失败。

### 8. 迁移遗留的小修

`DreamAuth2/InlineUtils.h`（补 include）、`DreamWarcraft/Frame.h`、`DreamWarcraft/Point.h`、`MHModule/MH.h` —— 均为 VS2019 迁移过程中暴露的必要修正。

## 四、验证结果

```powershell
& "C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\MSBuild\Current\Bin\MSBuild.exe" `
  DreamWarcraft.sln /t:Rebuild /p:Configuration=Debug /p:Platform=Win32 /m /nologo /v:m
```

- 退出码：`0`
- 错误：`0`
- 警告：`398`（以 `C4244` double→float、`C4018` 有符号/无符号比较为主，历史代码风格所致）
- 耗时：约 1 分钟（全量 Rebuild）

产物：

| 文件 | 大小 |
| --- | --- |
| `Debug/DreamWarcraft.dll` | 4.56 MB |
| `Debug/DreamAuth2.exe` | 1.59 MB |
| `Debug/MHLoader.exe` | 0.26 MB |
| `Debug/MHModule.dll` | 0.10 MB |
| `Debug/packer.exe` | 0.04 MB |
| `LastBuildOutput/DreamWarcraft.dll` | 5.21 MB（DLL + `Resource.mpq` 合并版） |
| `LastBuildOutput/DreamAuth2.exe` | 1.59 MB |

静态库产出：`lualib.lib`、`json-c.lib`、`SimpleUI_D.lib`、`DreamProtect.lib`。

## 五、本次提交的范围

**纳入提交**：上述 20 个源文件/工程文件的修改 + 本说明文档。

**不纳入提交**：纯构建产物——`Debug/`、`LastBuildOutput/`、`DreamWarcraft/Build Tools/out/*.bin`、`Library/lib/SimpleUI_D.lib`，以及每次构建自动重新生成的 `ResString.inc`、`ResStringId.inc`、`Embed.inc`、`Files.inc` 和各个 `.md5`。

另外，VS2019 重存工程文件时把仓库原有的 **LF 换行改成了 CRLF**，导致 `.vcxproj` 出现整文件级 diff 噪音。本次已统一改回 LF，使 diff 只保留语义改动（2338 行 → 106 行）。今后若再被 IDE 重存，可重复这一步：

```powershell
# 把 CRLF 改回 LF（仅对文本文件）
$b=[IO.File]::ReadAllBytes($p); $o=New-Object System.Collections.Generic.List[byte]
for($i=0;$i -lt $b.Length;$i++){ if($b[$i] -eq 13 -and $b[$i+1] -eq 10){ continue }; $o.Add($b[$i]) }
[IO.File]::WriteAllBytes($p, $o.ToArray())
```

## 六、已知限制与后续待办

1. **`DreamInstaller` 仍无法构建**：缺 `LastBuildOutput/!Release/` 下 11 个 payload。补齐方式：从 vcpkg `installed\x86-windows\bin\` 拷 `libcurl.dll` + `zlib1.dll`；自行编译 `ZLibWrap.dll`；用 `Public Release` 配置产出主程序；从 `Plugins\src\core\` 拷 Lua 脚本。
2. **`SubWCRev.exe` 缺失**（TortoiseSVN 组件）：`pre_build.cmd` 的版本号生成会静默跳过，`SVN_info.h` 沿用旧文件。
3. **398 个警告未清理**：主要来自历史代码的数值隐式转换与有符号/无符号比较，不影响构建。
4. **未做运行期验证**：`DreamWarcraft.dll` 的注入、登录、Lua 插件加载需要真实的 War3（1.24x–1.26a，构建号 6374/6378/6384/6387/6397/6401）与登录服务器，本次只验证到编译链接通过。

## 七、第三方依赖来源

| 依赖 | 来源 | 说明 |
| --- | --- | --- |
| `libcurl` | vcpkg（`$env:VCPKG_HOME = D:\Code\github\vcpkg`） | `installed\x86-windows\bin\libcurl.dll`（8.12.1-DEV，依赖同目录 `zlib1.dll`）；静态版在 `x86-windows-static\lib\libcurl.lib`（8.22.0） |
| `ZLibWrap` | [StreamletStudio/ZLibWrap](https://github.com/StreamletStudio/ZLibWrap)（MIT） | 不在 vcpkg；`Library/include/ZLibWrap.h` 文件头即 `Copyright (C) Streamlet`；仅导出 `ZWZipCompress` / `ZWZipExtract`，`DreamAuth2/AutoUpdate.cpp:131` 调用 `ZWZipExtract` 解压更新包 |
| `libzmq` | 仓库自带 `Library/lib/libzmq.dll` | 登录器与服务器通信用 |

链接配置见 `DreamWarcraft - General.props`：`PolarSSL.lib;ZlibWrap.lib;libcurl.lib;psapi.lib;libeay32.lib;ssleay32.lib`。