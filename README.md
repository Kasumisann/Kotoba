<div align="center">

<img src="icon.png" width="120" alt="ことば" />

<h1>ことば</h1>

<p><sub>言葉を、少しずつ。</sub></p>

<p>
  JLPT N5–N1 · 7811 词 · 15056 段发音<br/>
  离线优先，复习交给 FSRS-5
</p>

<p>
  <img src="https://img.shields.io/badge/release-v21-8a6d3b?style=flat-square" alt="release" />
  <img src="https://img.shields.io/badge/platform-Android%207.0%2B-6b7b8c?style=flat-square" alt="platform" />
  <img src="https://img.shields.io/badge/words-7811-7c8b5a?style=flat-square" alt="words" />
  <img src="https://img.shields.io/badge/Flutter-3.44-02569B?style=flat-square" alt="flutter" />
</p>

</div>

---

## 一句话

一个不催你的日语背词 App。

没有排行榜，没有打卡提醒，也没有"连续 365 天"的勋章。打开，学十个词，合上。第二天它会记得你停在哪儿。

复习什么时候来，由 FSRS-5 安排：会的词隔得久，错的词回来得快。

## 一个词，五道关

| | 动作 | 屏幕上会出现什么 |
|---|---|---|
| 认 | 看词，想意思 | 词、读音和一句例句 |
| 辨 | 再认一次，不给例句 | 只有词，四个释义里挑一个 |
| 读 | 听发音，选假名 | 读音被藏起来，四个假名里选 |
| 听 | 只听声音，选意思 | 屏幕上不出现词 |
| 写 | 把假名拼出来 | 拼错会亮出正确写法，再读一遍 |

五个动作走完，这个词才算"学过"。中间退出也没关系，下次点「学习」会接着上次的题。

## 一点设计

七套配色，名字都取自日本传统色：胡粉与焦茶、月白与黛、若竹与常磐、藤色与白群、朱砂与胡粉、桜鼠与茜、墨与金茶。深色、浅色都有，随时换。

词用明朝体，释义用黑体；假名注在汉字上方。还没作答的时候，长按某个选项，可以偷看它自己的释义——松手就收回去。

## 关于声音

发音不是在线合成，是提前生成好的 mp3：7811 个词、7245 句例句，一共 15056 段。

为了不让安装包涨到 290MB，它们按级别拆成了五个离线包：

| 级别 | 词音 | 句音 | 大小 | 下载 |
|---|---|---|---|---|
| N5 | 674 | 664 | 18 MB | [audio-n5.zip](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/audio-n5.zip) |
| N4 | 630 | 624 | 18 MB | [audio-n4.zip](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/audio-n4.zip) |
| N3 | 1659 | 1624 | 48 MB | [audio-n3.zip](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/audio-n3.zip) |
| N2 | 1778 | 1663 | 52 MB | [audio-n2.zip](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/audio-n2.zip) |
| N1 | 3070 | 2670 | 89 MB | [audio-n1.zip](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/audio-n1.zip) |

## 安装

1. 在手机上下载 [app-release.apk](https://github.com/Kasumisann/Kotoba/releases/download/v21onpublish/app-release.apk)（62.8 MB）；
2. 系统提示"禁止安装未知应用"时，允许浏览器安装；
3. 下载你正在学的那一级音频包（不下载也能用，发音会改用系统日语语音）；
4. 打开 ことば → 设置 → **离线音频包** → 选级别 → **导入** → 选中 zip。

## 数据

默认只存在这台手机上。卸载、换机、重装，记录都会跟着走——除非在「账号与同步」里绑一个邮箱，把它接回来。

云同步是可选的，只传学习记录。词库和音频不传。

## 更新

新版本会发在 [Releases](https://github.com/Kasumisann/Kotoba/releases)。应用内检查更新还在做，暂时手动下载覆盖安装即可，学习记录不会丢。

## 出处

- 词条：[JMdict](https://www.edrdg.org/jmdict/j_jmdict.html)（CC BY-SA 4.0）
- 中文释义：TomoShi Open Data（CC BY-SA 4.0）
- 级别：OpenJLPT（CC BY-SA 4.0，参考级别）
- 例句：JMdict 例句 + Tatoeba 中文
- 发音：edge-tts（ja-JP-NanamiNeural）

本仓库只用来放安装包和更新清单。

<details>
<summary>装完没有声音？</summary>

两种办法：在「设置 → 离线音频包」导入对应级别的 zip；或者确认手机系统里装了日语语音（设置 → 语言与输入 → 文字转语音 → 日语）。前者是提前录好的原声，后者是系统合成。
</details>

<details>
<summary>为什么 APK 和音频要分开下？</summary>

7811 个词、7245 句例句的 mp3 加起来 225MB。全塞进安装包，每次更新都要重下 290MB。按级别拆开后，安装包只有 63MB，音频包装一次就够。
</details>

<details>
<summary>需要联网吗？</summary>

背词、发音、统计都不需要。只有两件事会用到网络：可选的邮箱云同步，以及以后的应用内更新检查。
</details>

<details>
<summary>怎么换词书？</summary>

首页点「修改」，选 N5–N1 任一级别。已学记录按词保留，换书不会清空。
</details>

<div align="center">
<sub>ことば — 言葉を、少しずつ。</sub>
</div>
