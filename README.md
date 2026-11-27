# 英语长难句分析智能体

**[打开在线分析器 · Open the web analyzer](https://sentence.turtlebayedu.com)**　｜　[下载技能包 · Download the skill](https://github.com/shelfom/english-long-sentence-agent/releases/latest/download/mba-long-sentences.zip)

**MBA · Minus Before Add · 先减后加**

**海归湾国际教育 Turtle Bay International Education（天津）** 的长难句拆解法，做成了一个 AI 技能（Skill）。

装好之后，把任何英文长难句发给 AI，它会按 MBA 六步给你完整分析：

1. **原句**：多少词、几个句号
2. **大词换小**：把超纲词换成 A2 / KET 级别的小词
3. **先减**：在每个修饰语的信号词处回车、打开括号（不关括号），逐行说明为什么在这里下刀、它修饰谁、起什么作用
4. **骨架**：去掉所有括号，剩下的主干句
5. **后加**：把每一块按顺序加回去，谁修饰谁一目了然
6. **说简单 + 中文意译**：A2 英语复述，再给出自然地道的中文翻译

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
