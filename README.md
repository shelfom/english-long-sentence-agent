# 英语长难句分析智能体

**[打开在线分析器 · Open the web analyzer](https://sentence.turtlebayedu.com)**　｜　[下载技能包 · Download the skill](https://github.com/shelfom/english-long-sentence-agent/releases/latest/download/mba-long-sentences.zip)

**MBA · Minus Before Add · 先减后加**

**海归湾国际教育 Turtle Bay International Education（天津）** 的长难句拆解法，做成了一个 AI 技能（Skill）。

**十一步读懂长难句** · 粘贴英文或上传照片，从句中的标点开始读。

1. 切割　在标点处换行，先看清整句。
2. 换词　保留标点切出的大块，在块内把 C1 及以上的难词逐一换成初学者认识的日常小词（A2）。换上去的词要比原词简单得多；找不到这样的小词，原词就留着，配上中文。
3. 减法　从大块慢慢切成小块。用圆括号标短语、方括号标从句，每切一处就看相应中文。
4. 骨架　修饰语淡去，留在原处读英文主干和它的中文。
5. 加法　把词块逐个加回原位，每加一块读一块中文。
6. 翻译　读完整简化句的自然中文译文。

**原句**　逐个还原难词。接着用原句快速重走 **7 切割、8 减法、9 骨架、10 加法、11 翻译**。

**讲完**　译文读完，这一句就讲完了。想回看，可以选任意一步；也可以换一个新句子。

网页版输入英文后按 Enter 开始，Shift+Enter 换行。每一步会自动演示，切分、加括号和加回词块时带有短促的打字声。一步讲完，底部的大按钮会闪动，按 Enter 或点它进入下一步。从第 7 步起，原句速读自动连播到结尾，同样逐块显示中文。分析还在进行时，画面上会先显示已经拆出的分块。

海归湾国际教育 · 400-061-6820 · Stephanie 186 1253 0608 · Maggie 138 0303 9029

---

## 安装 Install

### Claude 网页版 / 桌面版（claude.ai）
1. 下载技能包：<https://github.com/shelfom/english-long-sentence-agent/releases/latest/download/mba-long-sentences.zip>
2. 打开 **Settings → Capabilities → Skills**，点 **Upload skill**，选中刚下载的 zip。
3. 打开开关即可。

### Claude Code
```
/plugin marketplace add shelfom/english-long-sentence-agent
/plugin install tb-mba@turtle-bay
```

### 其他支持 Agent Skills 的工具（Codex、CodeBuddy / WorkBuddy 等）
把 zip 解压后的 `mba-long-sentences` 文件夹放进该工具的 skills 目录。

---

## 使用 Use

直接发句子就行：

> 帮我用 MBA 分析：Scientists who had spent years studying the ice sheets, worried that rising temperatures might speed up the melting, warned that coastal cities could face far greater risks than previously estimated.

中文提问 → 中文讲解；英文提问 → 英文讲解附中文注释。一次发一段也可以，它会逐句分析。

---

MBA · Minus Before Add — 海归湾国际教育 Turtle Bay International Education
