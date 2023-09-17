# 如何播放视频

DashPlayer 支持常见的视频格式，以及 srt 字幕格式。

点击右下角的 “+”，选择一个视频文件以及对应的 srt 字幕文件，即可开始播放。

## 想播放在线视频？

目前 DashPlayer 只支持本地视频文件，但市面上有很多好用的视频下载工具，你可以通过它们将视频下载下来。

- Windows 平台：[Internet Download Manager (IDM)](https://www.internetdownloadmanager.com/)
- macOS 平台：[Downie](https://software.charliemonroe.net/downie/)

## 没有字幕文件怎么办?

可以使用 AI 生成字幕，OpenAI 家的 [Whisper](https://openai.com/research/whisper) 模型生成字幕的效果很好，有很多软件支持通过这个模型生成字幕。

- [Memo](https://memo.ac/) Windows/macOS
- [MacWhisper](https://goodsnooze.gumroad.com/l/macwhisper) macOS


# 如何控制播放
## 通过键盘快捷键控制播放

DashPlayer 默认快捷键如下

- 上一句：“←” 或 “a”
- 下一句：“→” 或 “d”
- 重复当前句：“↓” 或 “s”
- 暂停/播放：“上” 或 “w” 或 “space”

## 使用蓝牙手柄控制播放

### 蓝牙手柄控制的原理

八位堂家的 [Zero2](https://www.8bitdo.cn/zero2/) 蓝牙手柄可当做蓝牙键盘使用，通过安装键盘映射软件后映射为如上快捷键，即可实现通过蓝牙手柄控制播放

### 键盘映射软件推荐

- [Karabiner-Elements](https://karabiner-elements.pqrs.org/) macOS，支持为每个键盘创建单独的映射
- [PowerToys](https://github.com/microsoft/PowerToys) Windows，微软官方工具

# 机器翻译

DashPlayer 目前支持使用：

- 腾讯云翻译字幕
- 有道云翻译单词
- 调用 [Bob](https://bobtranslate.com/) 翻译单词（macOS）

Bob 相关[文档](https://bobtranslate.com/guide/integration/applescript.html)

要启用翻译功能，需要申请[腾讯云](https://console.cloud.tencent.com/cam/capi)和[有道云](https://ai.youdao.com/console/#/service-singleton/text-translation)的密钥，并在设置中填入

<img width="912" alt="image" src="https://github.com/solidSpoon/DashPlayer/assets/39454841/b2dc5727-3c09-423a-9f1d-5d4647b74896">