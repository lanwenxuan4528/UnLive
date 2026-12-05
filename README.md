# UnLive｜虚拟现场聆听

把一首歌带进演唱会或 Livehouse，换个位置，听听同一段音乐在不同场地里的变化。

**[体验交互 Demo](https://lanwenxuan4528.github.io/UnLive/) · [阅读产品案例（PDF）](./unlive_case_.pdf) · [观看演示视频（MP4）](https://lanwenxuan4528.github.io/UnLive/unlive_demo.mp4)**

> 演示视频为录屏，空间音频效果在视频中不太明显。想体验实际听感，可以先[下载示例音频（MP3）](https://lanwenxuan4528.github.io/UnLive/unlive_sample.mp3)，再上传到[在线 Demo](https://lanwenxuan4528.github.io/UnLive/)，切换场地和聆听位置试听。

![UnLive 的演唱会与 Livehouse 场景](./unlive-scenes.webp)

## 产品概览

UnLive 是一个在浏览器里运行的虚拟现场聆听原型。它探索的是：能否把场地和座位变成可操作的播放选项，让听众用同一首歌比较现场听感？

- **选择场地**：在开阔的演唱会和近距离的 Livehouse 之间切换。
- **移动听众位置**：在场地图上点选或拖动，比较不同位置的声音方向与空间感。
- **调整效果强度**：在播放时调整现场效果，试听同一段音乐在不同设置下的变化。

原型使用 Web Audio API 在浏览器中解码音频，实时处理声像和合成混响。

## 快速体验

1. 打开 [交互 Demo](https://lanwenxuan4528.github.io/UnLive/)，选择一首本地音乐。支持 MP3、WAV 和 FLAC，最大 50 MB。
2. 手边没有音乐时，可以先 [下载示例音频（MP3）](https://lanwenxuan4528.github.io/UnLive/unlive_sample.mp3)，再把它选入 Demo。
3. 选择场地并播放。试着从靠近舞台的位置移动到看台，再切换场地，比较同一段音乐的听感。

## 项目资料

| 资料 | 内容 |
| --- | --- |
| [产品案例（PDF）](./unlive_case_.pdf) | 项目背景、产品方案与设计过程 |
| [演示视频（MP4）](https://lanwenxuan4528.github.io/UnLive/unlive_demo.mp4) | 查看原型的操作流程 |
| [用户测试分析（PDF）](./unlive_test.pdf) | 查看测试记录与分析 |
| [作品集网页](https://lanwenxuan4528.github.io/UnLive/portfolio.html) | 浏览网页版项目展示 |
