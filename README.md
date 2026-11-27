# Bilingual Dialogue Subtitle Translator

一个 [Claude Code](https://claude.com/claude-code) skill，把任意语言的 SRT 字幕做成双语字幕：每条字幕保留原文一行，再加一行译文，序号和时间轴原样保留。

翻译由 Claude 完成。仓库里的 Python 脚本负责切分任务、校验对齐、记录审查结果和组装输出，不调用任何翻译 API，只用 Python 标准库。

## 特点

- **任意语言对**：原文和目标语言都可以指定；没说目标语言时默认译成简体中文。
- **上下顺序可选**：默认原文在上、译文在下，也可以让译文在上（比如"中文在上"）。
- **逐条对齐**：每条字幕只翻译它自己的内容，不把下一条的意思提前，也不合并字幕。单独成条的短句（如 `Because` → `因为`）、重复的字幕、被拆开的半句话都会各自保留。
- **强制审查**：每批译文都要经过逐条对齐审查，并写下审查回执；译文改动后回执自动失效，必须重新审查才能组装。
- **保守的 ASR 纠错**：只在上下文足够明确时修正语音识别错误，原始文本始终作为对齐锚点保留。
- **输出规范**：UTF-8 无 BOM、LF 换行，每条字幕固定两行文本。

## 输出示例

默认 `source-first`（原文在上）：

```srt
1
00:00:00,940 --> 00:00:03,460
I know AI can help generate slides.
我知道AI能帮助生成幻灯片。
```

`target-first`（译文在上）：

```srt
1
00:00:00,940 --> 00:00:03,460
我知道AI能帮助生成幻灯片。
I know AI can help generate slides.
```

## 安装

需要 Python 3.9 及以上。把仓库克隆到 Claude Code 的 skills 目录：

```bash
# 所有项目可用
git clone https://github.com/dlcpvp/bilingual-dialogue-subtitle-translator \
  ~/.claude/skills/bilingual-dialogue-subtitle-translator

# 或只在某个项目里可用
git clone https://github.com/dlcpvp/bilingual-dialogue-subtitle-translator \
  .claude/skills/bilingual-dialogue-subtitle-translator
```

## 使用

直接用自然语言告诉 Claude 即可，它会按 [SKILL.md](SKILL.md) 的流程完成：

| 你说的话 | Claude 的做法 |
|---|---|
| 把 lecture.srt 做成中英双语字幕 | 英文译成简体中文，英文在上 |
| 把 lecture.srt 做成中英双语字幕，中文在上 | 同上，但加 `--order target-first` |
| 把这个日语字幕翻成英文双语字幕，英文在上 | `--source-lang Japanese --target-lang English --order target-first` |
| Make bilingual subtitles for talk.srt | 没说目标语言，默认译成简体中文 |
| ……每批最多 20 条 | `--max-cues 20` |

结果默认保存在原文件旁边，文件名为 `<原文件名>_bilingual.srt`。

## 工作流程

```text
prepare ──► 翻译每一批 ──► review（逐条审查）──► 写审查回执 ──► finish
   │         translation_N.tsv     review_N.txt      review_N.tsv      输出 SRT
   └─ 在系统临时目录建立工作目录，生成 task_N.txt
```

1. **prepare**：校验原文 SRT，按条数和字符数切成若干批，每批生成一个 `task_N.txt`。
2. **翻译**：Claude 为每批写一个 `translation_N.tsv`，每条字幕一行。
3. **review**：生成 `review_N.txt`，并排列出每条的原文、修正后的原文和译文，供逐条核对。
4. **审查回执**：核对完成后写 `review_N.tsv`，记录当前译文文件的 SHA-256 和每条的 `OK`。
5. **finish**：检查所有批次的锚点和回执，复制原始时间轴，按指定顺序组装输出，成功后删除工作目录。

## 参数说明

脚本出错时会打印 `error: ...` 并以退出码 1 结束。

### `scripts/compact_srt.py prepare`

校验原文并生成翻译任务。

| 参数 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| `--source` | 是 | — | 原始 SRT 文件路径 |
| `--source-lang` | 否 | `English` | 原文语言名称，会写进任务文件和审查文件 |
| `--target-lang` | 否 | `Simplified Chinese` | 目标语言名称 |
| `--max-chars` | 否 | `4000` | 每批大约包含的原文字符数（按字符算，不是 token）。中文、日文信息密度高，可以调小 |
| `--max-cues` | 否 | `60` | 每批最多包含的字幕条数 |

单条字幕永远不会被拆到两批里。命令会输出工作目录路径，后续步骤都要用到它。

### `scripts/compact_srt.py review`

为某一批生成对齐审查文件 `review_N.txt`。

| 参数 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| `--workdir` | 是 | — | `prepare` 输出的工作目录 |
| `--part` | 是 | — | 批次编号，从 1 开始 |

### `scripts/compact_srt.py finish`

校验所有批次并组装最终的双语 SRT。

| 参数 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| `--workdir` | 是 | — | `prepare` 输出的工作目录 |
| `--output` | 否 | 原文件旁的 `<原文件名>_bilingual.srt` | 输出路径 |
| `--order` | 否 | `source-first` | `source-first`：原文在上；`target-first`：译文在上 |
| `--overwrite` | 否 | 关 | 允许覆盖已存在的输出文件（永远不会覆盖原文件） |
| `--keep-workdir` | 否 | 关 | 成功后保留工作目录，用于调试 |

`--order` 只影响最终排版，翻译文件和审查流程两种顺序完全一样，所以组装时才决定也来得及。

### `scripts/merge_and_validate_srt.py`

检查一个已经翻译好的完整双语 SRT，或者合并旧流程留下的分块译稿。`--input` 和 `--chunks-dir` 二选一。

| 参数 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| `--source`, `-s` | 是 | — | 原始 SRT 文件路径 |
| `--input`, `-i` | 二选一 | — | 要检查的完整双语 SRT（只检查，不修改） |
| `--chunks-dir`, `-d` | 二选一 | — | 存放 `translated_part<N>.srt` 的分块目录（由 `split_srt.py` 创建） |
| `--output`, `-o` | 合并时必填 | — | 合并后的输出路径，只用于 `--chunks-dir` |
| `--order` | 否 | `source-first` | 文件里两行的顺序，取值同上 |
| `--overwrite` | 否 | 关 | 允许覆盖已存在的输出文件，只用于 `--chunks-dir` |
| `--keep-workdir` | 否 | 关 | 合并后保留分块目录，只用于 `--chunks-dir` |

### `scripts/split_srt.py`

旧流程用的切分工具，也可以单独用来检查 SRT 格式。

| 参数 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| `--input`, `-i` | 是 | — | 原始 SRT 文件路径 |
| `--output-dir`, `-o` | 切分时必填 | — | 写入 `chunk_<N>.srt` 的目录，必须是新目录或空目录 |
| `--chunk-size`, `-c` | 否 | `300` | 每块最多包含的字幕条数 |
| `--validate-only` | 否 | 关 | 只检查格式，不切分 |

## 中间文件格式

**`translation_N.tsv`**：每条字幕一行，按 ID 顺序，用真正的制表符分隔，没有表头。

```text
ID<TAB>原文<TAB>译文
ID<TAB>原文<TAB>译文<TAB>修正后的原文
```

- 第二列必须和 `task_N.txt` 里的原文**完全一致**，脚本靠它确认每行对应哪条字幕。
- 第四列可选，只在需要修正语音识别错误时填写；输出里显示修正后的原文。
- 原文中的换行会合并成一行：通常用一个空格连接，两个中日文字之间或挨着全角标点时不加空格。

**`review_N.tsv`**：第一行是 `review_N.txt` 里给出的 `SHA256<TAB>...`，之后每条一行 `ID<TAB>OK`。

## 脚本能检查什么

能检查的：序号和时间轴与原文一致、条数一致、每条正好两行文本、原文锚点匹配、审查回执与当前译文一致，以及上下两行是否整体放反。最后一项按每条字幕哪一行更接近原文来判断，多数字幕看起来放反时才报错。

不能检查的：**译文是否准确**。这一点只能靠审查步骤逐条核对，脚本的"STRUCTURE PASS"不代表翻译正确。

## 输入要求

标准 SRT：序号从 1 开始连续递增，时间戳用逗号分隔毫秒（`00:00:01,000`），每条至少一行文本。不支持 VTT、没有序号的字幕或纯文本转录稿，需要先转换成 SRT。详见 [SRT 格式说明](references/srt_format_guide.md)。

## 项目结构

```text
SKILL.md                          Claude 执行的完整流程说明
scripts/
  compact_srt.py                  主流程：prepare / review / finish
  merge_and_validate_srt.py       检查完整双语 SRT，或合并分块译稿
  split_srt.py                    SRT 格式检查与切分（旧流程）
references/
  srt_format_guide.md             输入输出格式规范
  dialogue_asr_glossary.md        语音识别纠错指南
examples/                         英译中示例输入和输出
tests/                            回归测试
```

## 运行测试

```bash
python3 -m unittest discover -s tests
```
