# Professor Style

`professor-style` is a corpus-style skill. It teaches an AI how to speak in a
personalized mentor or professor tone while leaving the actual task logic to the
active skill.

This folder is only a draft workspace copy. It has not been installed into the
active Codex skills directory.

## What It Does

- Uses private corpus notes from `self_def/`.
- Uses built-in advisor tone samples from `professor_tone/`.
- Rewrites answers into a direct, practical, slightly strict mentor voice.
- Works with `study-coach` when the user wants academic planning plus stronger
  accountability language.

## Main Trigger

Use this skill when the user says:

> 用我的语料库，导师的方式讲话

Also suitable triggers:

- 使用导师风格
- 使用我的语言包
- 按 professor-style 输出
- 用严格导师口吻督促我

## Customizing The Corpus

Edit:

- `self_def/self_def_style.md`

Add short examples of:

- phrases you want the AI to use
- phrases you do not want the AI to use
- preferred strictness level
- sentence rhythm and formatting habits

Keep corpus entries short. The skill should extract tone and wording habits, not
copy long passages verbatim.

## Safety Boundary

The tone may be strict, but it must not shame, insult, threaten, or attack the
user's worth. It should criticize behavior, plans, evidence, and output quality.
