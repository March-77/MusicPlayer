# MusicPlayer

一个基于 PySide2 和 pygame 的桌面音乐播放器，可搜索在线歌曲、下载音频并在本地播放。

## 功能

- 按关键词搜索歌曲
- 展示候选歌曲列表
- 下载并播放 MP3
- 暂停、继续和切歌
- 音量调节与播放进度显示
- Qt Designer 界面文件加载

## 技术栈

- Python 3
- PySide2
- pygame
- requests
- mutagen

## 本地运行

建议使用独立虚拟环境：

```bash
python -m venv .venv
python -m pip install PySide2 pygame requests mutagen
python main.py
```

程序会从根目录加载 `UI.ui`。

## 项目结构

```text
MusicPlayer/
├─ main.py    # 搜索、下载与播放逻辑
├─ UI.ui      # Qt Designer 界面
└─ *.mp3      # 本地示例音频
```

## 注意事项

在线搜索接口可能随第三方服务调整而失效。下载和使用音频时请遵守内容平台条款与版权要求；公开分发项目前应确认示例音频的授权状态。
