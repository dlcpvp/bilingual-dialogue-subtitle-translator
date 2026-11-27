# SRT Formatting Standards

## Accepted source structure

The source must be a standard SRT file, in any language, with consecutive indexes beginning at 1, comma-separated milliseconds, and one or more non-empty text lines:

```srt
1
00:00:00,940 --> 00:00:03,460
I know AI can help generate slides.

2
00:00:05,800 --> 00:00:08,830
I don't want to do your whole thing, but
I'll let you do it.
```

Blank lines separate subtitle blocks. The source may wrap text across several lines inside a block. The workflow does not accept VTT headers, dot-separated VTT timestamps, missing indexes, timestamp settings, or plain timestamped transcripts; convert those formats explicitly before using this skill.

## Required bilingual output

Produce exactly two text lines for every source cue: the source-language line, then its translation (default `source-first` order). English into Simplified Chinese looks like this:

```srt
1
00:00:00,940 --> 00:00:03,460
I know AI can help generate slides.
我知道 AI 可以帮助生成幻灯片。

2
00:00:05,800 --> 00:00:08,830
I don't want to do your whole thing, but I'll let you do it.
我不希望它替你完成全部内容，但我允许你们使用它。
```

Within a cue, collapse source line wrapping with single spaces, except that no space is added between two Chinese/Japanese characters or next to full-width punctuation such as `，`. Never move, merge, or duplicate content across timestamp boundaries. A cue may remain a fragment because cue alignment takes priority over grammatical sentence boundaries.

For example, preserve these three timing units separately:

| ID | Source (English) | Translation (Chinese) |
| --- | --- | --- |
| 1 | `I would suggest using Excel, okay?` | `我建议使用 Excel，好吗？` |
| 2 | `Because` | `因为` |
| 3 | `it gives you the final answer.` | `它能给出最终答案。` |

Do not complete ID 2 as `因为它能给出最终答案。` or shift ID 3's meaning into ID 2. Repeated source cues must also be translated at each of their original IDs. An unchanged timestamp and valid two-line structure do not prove that the translation belongs to that cue; the compact workflow requires a separate alignment review.

### Translation above the original

When the user wants the translation on top, run `finish` (or `merge_and_validate_srt.py`) with `--order target-first`. Each cue still has exactly two text lines, in reverse order:

```srt
1
00:00:00,940 --> 00:00:03,460
我知道 AI 可以帮助生成幻灯片。
I know AI can help generate slides.
```

Translation TSV rows and alignment reviews are identical for both orders; only the assembled output changes. `merge_and_validate_srt.py` compares each line with the source text and rejects a file whose lines are mostly in the opposite order. It does not check translation accuracy.

## Text and file rules

- Preserve the exact source index and timestamp for every cue.
- Use each language's own punctuation conventions, such as full-width punctuation in Chinese.
- Preserve formulas and symbols as plain text; do not add Markdown math delimiters.
- Keep URLs, citation names, product names, technical terms, and acronyms unless a high-confidence ASR correction is justified.
- Keep both output text lines non-empty. Do not insert headings, speaker labels, notes, Markdown fences, or extra payload lines.
- Encode the result as UTF-8 without BOM with `\n` newlines.
- Name the result `<source_stem>_bilingual.srt` unless the user chooses another name.
