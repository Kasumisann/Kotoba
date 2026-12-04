<div align="center">

<img src="icon.png" width="120" alt="ことば" />

<h1>ことば</h1>

<p>
  JLPT N5–N1 · 7811 词 · 15056 段发音<br/>
  基于Flutter开发的日语背单词软件
</p>

<p>
  <a href="https://github.com/Kasumisann/Kotoba/releases/tag/v21onpublish">
    <img src="https://img.shields.io/badge/release-v21-2ea44f" alt="release" />
  </a>
  <img src="https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white" alt="android" />
  <img src="https://img.shields.io/badge/Flutter-3.44-02569B?logo=flutter&logoColor=white" alt="flutter" />
  <img src="https://img.shields.io/badge/words-7811-8a6d3b" alt="words" />
  <a href="https://github.com/Kasumisann/Kotoba/releases">
    <img src="https://img.shields.io/badge/GitHub-Releases-181717?logo=github&logoColor=white" alt="github" />
  </a>
</p>

</div>

---

## 说明

已支持的平台：

- Android 7.0+

需要自行配备日文输入法

## 简介

ことば 是一个面向 JLPT N5–N1 的日语词汇学习应用，使用 Flutter 开发。

每个词条依次经过认词、辨义、读音、听音、拼写五个环节；复习时间由 FSRS-5 算法计算。

## 功能

- 覆盖 JLPT N5–N1，共 7811 个词条，释义为中文并标注词性。
- 五个学习环节：认词（附例句）、辨义（无例句）、读音（听音选假名）、听音（听音选义）、拼写（输入假名）。
- 复习按 FSRS-5 的到期时间安排；新词按词书的随机顺序推进。
- 支持中断续学、斩词、收藏、连续学习天数与学习统计。
- 可选云同步（Supabase 账号），用于重装或更换设备后恢复学习记录。

## 安装

1. 下载 [app-release.apk](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/app-release.apk)（62.8 MB）并安装。系统提示"禁止安装未知应用"时，请允许浏览器安装。
2. 下载与学习级别对应的离线音频包（可选，见下一节）。
3. 打开 ことば，进入 **设置 → 离线音频包**，选择级别并导入 zip 文件。

## 离线音频包

安装包不包含词音与句音。音频按级别单独分发，导入后可完全离线播放原声；未导入时，应用使用系统日语语音朗读。

- **N5**：[audio-n5.zip](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/audio-n5.zip)，18 MB，674 条词音、664 条句音
- **N4**：[audio-n4.zip](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/audio-n4.zip)，18 MB，630 条词音、624 条句音
- **N3**：[audio-n3.zip](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/audio-n3.zip)，48 MB，1659 条词音、1624 条句音
- **N2**：[audio-n2.zip](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/audio-n2.zip)，52 MB，1778 条词音、1663 条句音
- **N1**：[audio-n1.zip](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/audio-n1.zip)，89 MB，3070 条词音、2670 条句音

## 数据与隐私

- 学习记录默认仅保存在本机，不上传至任何服务器。
- 云同步为可选功能，开启后仅上传学习记录，不包含词库与音频。
- 卸载或更换设备会清除本地记录；如需保留，请先绑定邮箱账号进行同步。

## 更新

新版本发布在 [Releases](https://github.com/Kasumisann/Kotoba/releases) 页面。当前版本需手动下载并覆盖安装，学习记录不受影响；应用内检查更新功能尚在开发中。

## 出处

- 词条：[JMdict](https://www.edrdg.org/jmdict/j_jmdict.html)（CC BY-SA 4.0）
- 中文释义：TomoShi Open Data（CC BY-SA 4.0）
- 级别：OpenJLPT（CC BY-SA 4.0，参考级别）
- 例句：JMdict 例句与 Tatoeba 中文
- 发音：edge-tts（ja-JP-NanamiNeural）

本仓库用于分发安装包与更新清单。
