<div align="center">

<img src="icon.png" width="140" alt="ことば" />

<h1>ことば（Kotoba）</h1>

<p>
  <b>JLPT N5–N1 日语背单词 App</b><br/>
  离线优先 · FSRS-5 间隔重复 · 四阶段轮换学习
</p>

<p>
  <a href="https://github.com/Kasumisann/Kotoba/releases/tag/v21onpublish">
    <img src="https://img.shields.io/badge/release-v21-2ea44f?style=flat-square" alt="release" />
  </a>
  <img src="https://img.shields.io/badge/platform-Android%207.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="platform" />
  <img src="https://img.shields.io/badge/Flutter-3.44-02569B?style=flat-square&logo=flutter&logoColor=white" alt="flutter" />
  <a href="https://github.com/Kasumisann/Kotoba/releases">
    <img src="https://img.shields.io/github/downloads/Kasumisann/Kotoba/total?style=flat-square" alt="downloads" />
  </a>
</p>

</div>

## 下载

**安装包（Android 7.0 及以上）**

| 文件 | 大小 | 下载 |
|---|---|---|
| app-release.apk | 62.8 MB | [下载](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/app-release.apk) |

**离线音频包（按你正在学的级别选一个）**

| 级别 | 大小 | 下载 |
|---|---|---|
| N5 | 18 MB | [audio-n5.zip](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/audio-n5.zip) |
| N4 | 18 MB | [audio-n4.zip](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/audio-n4.zip) |
| N3 | 48 MB | [audio-n3.zip](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/audio-n3.zip) |
| N2 | 52 MB | [audio-n2.zip](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/audio-n2.zip) |
| N1 | 89 MB | [audio-n1.zip](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/audio-n1.zip) |

## 安装

1. 用手机浏览器下载上面的 APK；
2. 系统提示"禁止安装未知应用"时，按提示允许浏览器安装；
3. 安装并打开「ことば」；
4. 把对应级别的音频 zip 下载到手机；
5. App 内：设置 → **离线音频包** → 选择级别 → **导入** → 选中 zip。

> 不导入音频包也能背词，发音会改用系统日语语音；导入后可完全离线播放原声。

## 功能

- JLPT N5–N1 词库，中文释义带词性
- 四阶段轮换：认词 → 辨义 → 听音 → 拼写
- FSRS-5 间隔重复，按到期日自动排复习
- 乱序推进，支持中断续学
- 斩词 / 收藏 / 连续天数 / 学习统计
- 可选云端同步（Supabase 账号）

## 界面

<!--
把截图上传到仓库的 screenshots/ 目录后，用下面的写法展示：

| 首页 | 学习 | 单词详情 |
|---|---|---|
| ![首页](screenshots/home.png) | ![学习](screenshots/study.png) | ![详情](screenshots/detail.png) |
-->

*截图待补充。*

## 数据与隐私

- 学习记录默认只保存在本机；
- 词条与音频来源：JMdict、TomoShi Open Data、OpenJLPT（CC BY-SA 4.0）；音频由 edge-tts 离线合成；
- 云端同步为可选功能，开启后仅上传学习记录，不含词库与音频。

## 反馈

欢迎通过 [Issues](https://github.com/Kasumisann/Kotoba/issues) 反馈问题或建议。
