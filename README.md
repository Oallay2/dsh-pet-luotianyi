# 洛天依桌宠 · DeepSeek Harness

给 [dsh-pet](https://github.com/PC2005-cloud/dsh-pet) 换上洛天依 V4 的三维外观。**106 段透明动画**覆盖待机、点击回应、拖拽、桌面移动、随机表演、余额和工作状态。点点她看她偷笑，或者右键点播骑木马、踢毽子和音乐泡泡。

**[下载完整动画包 v1.0.0，约 215 MiB](https://github.com/Oallay2/dsh-pet-luotianyi/releases/download/v1.0.0/dsh-pet-luotianyi-v1.0.0.zip)**　·　[发布页](https://github.com/Oallay2/dsh-pet-luotianyi/releases/latest)　·　[106 段动作清单](ACTIONS.md)　·　[看 10 秒同屏预览](https://github.com/Oallay2/dsh-pet-luotianyi/raw/refs/heads/main/docs/preview.mp4)

[![洛天依六段动作预览，包含骑木马、荡秋千、重力压缩、写代码、悠闲哼歌和堆雪人](docs/preview.jpg)](https://github.com/Oallay2/dsh-pet-luotianyi/raw/refs/heads/main/docs/preview.mp4)

> **请在 Releases 下载 `dsh-pet-luotianyi-v1.0.0.zip`。** GitHub 自动生成的 `Source code` 和绿色 Code 按钮里的 ZIP 只含文档、校验清单和预览。完整安装包还包含 `main-animation` 文件夹。

## Windows 安装

已在 Windows 的 DeepSeek Harness `0.2.1-rc.2` 和 dsh-pet `0.3.7` 上验证。动画为 640 × 360、24 帧/秒、VP9 透明 WebM，无需 Blender 或额外的视频生成工具。

### 1. 启用原插件

安装 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)，打开应用中的「插件管理」，搜索并安装 `dsh-pet`。重启一次，确认能看到原桌宠。**已经在用 dsh-pet 的用户直接从第 2 步开始。**

### 2. 解压并备份

从系统托盘退出 DeepSeek Harness。解压下载的完整动画包，在文件资源管理器地址栏粘贴以下路径，按回车。

```text
%USERPROFILE%\.dsh\dsh-pet
```

- 如果自己设置过 `DSH_HOME`，请用该目录下的 `dsh-pet` 文件夹。也可以从插件设置中的「高级配置」查看实际用户目录。
- 如果插件已运行过，但目录仍不存在，可以新建。已有 `main-animation\webm` 时，先将原来的 `webm` 文件夹改为未使用的名字，例如 `webm-原备份`，方便还原。
- 保留现有 `main-config.jsonc`、对话记录和其他素材。

### 3. 复制一个文件夹

将解压得到的 **`main-animation`** 整个复制到上一步打开的 `dsh-pet` 目录。已有同名文件夹时合并目录。检查 `webm` 下是否直接包含 **106 个 .webm 文件**。不要多套一层压缩包名称。

```text
%USERPROFILE%\.dsh\dsh-pet\
└── main-animation\
    └── webm\
        ├── 待机呼吸休闲.webm
        ├── 点击回应-元气挥手.webm
        ├── 骑木马.webm
        ├── 荡秋千.webm
        └── ……
```

### 4. 打开桌宠，试播一个动作

重新启动 DeepSeek Harness，在桌宠设置里把名称改为 **洛天依**。想单独放在桌面就选「仅桌面」，也想在应用内显示就选「两者都显示」。保存设置。

右键洛天依，依次选择 **动作 → 玩耍 → 骑木马**。如果她坐上棕色木马、双手扶稳并跟着摇动，换装就成功了。也可以试试「荡秋千」和「堆雪人」。

## 常见问题

| 现象 | 检查方法 |
| --- | --- |
| 还在显示原来的蓝鲸 | 确认文件在 `main-animation\webm\骑木马.webm`，核实 `DSH_HOME` 和所用的主宠物，再从托盘完全退出后重开。 |
| 应用里有，桌面没有 | 检查显示位置。首次使用桌面模式需等插件准备好 Electron 运行时。 |
| 同时出现两只 | 选了两处显示时，应用和桌面各有一只。只保留桌面显示即可。 |
| 名字、台词或表情包仍对应原角色 | 动画包只替换主宠物的动作视频。显示名和人设可在插件设置中单独修改，表情包仍由插件管理。 |
| 某些动作的文件名里还有“鲸鱼” | 文件名用来匹配插件事件，改名会影响播放。例如 `鲸鱼吐泡泡特效.webm` 对应洛天依唱出的音符泡泡。 |
| 已有其他宠物或自定义动画 | 共用主动画目录的实例会一起更换。拥有独立素材目录的额外宠物不会被这个包替换。 |

## 更新与还原

更新前先退出应用，把当前的 `webm` 文件夹改名保留，再按安装步骤复制新版。要恢复原来的蓝鲸，退出应用后将洛天依的 `webm` 文件夹移出或改名，让插件回落到内置动画。如果有原备份，则把备份改回 `webm`。重启应用，按需恢复显示名和显示位置。

## 可选的完整性检查

在下载文件所在目录打开 PowerShell，运行以下命令，将结果与发布页上的 SHA-256 比对。[逐文件校验清单](SHA256SUMS.txt) 也在安装包中。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\dsh-pet-luotianyi-v1.0.0.zip
```

## 来源和使用范围

本项目是非官方同人动画包，仅供个人非商业使用。动画使用 Blender 三维渲染。原插件负责交互、漫游、对话和余额等功能，安装包不会改写这些功能或用户配置。

- 原桌宠插件及动作设计参考来自 [PC2005-cloud / dsh-pet](https://github.com/PC2005-cloud/dsh-pet)。本包沿用动画命名和事件映射。
- [洛天依 V4 公式服模型 ver2.0](https://bowlroll.net/file/274910) 的版权所属为上海天矢禾念娱乐有限公司。建模和绑定由 Nanoda、Kinsama 完成。
- 请遵守原作者与权利方的使用说明，未经许可禁止用于盈利。包内仅提供渲染后的媒体和说明，不提供模型、贴图或三维工程。原插件的开源许可不代表对角色或模型的授权。
