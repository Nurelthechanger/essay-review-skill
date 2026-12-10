# essay-review: a Claude skill for college essay reviews

A [Claude skill](https://support.claude.com/en/articles/12512180-use-skills-in-claude) that reviews college application essays (Common App personal statements, supplements, "why us" essays) on four criteria, **Values, Perspective, Authenticity and Craft**, in the format and voice of the essay commentaries in *The Ivy League Playbook* (Athena Education, Penguin Random House India, 2024).

## Install

### Claude (web, desktop, mobile)

1. Download **[essay-review.zip](https://github.com/Nurelthechanger/essay-review-skill/raw/main/essay-review.zip)**. Use this archive rather than `SKILL.md` alone: the skill also needs the two files in `references/`, which are inside the zip.
2. In Claude, open **Customize > Skills**, click **+**, choose **Create skill**, then **Upload a skill**, and pick the file you downloaded.

Don't upload the archive from GitHub's green **Code > Download ZIP** button: it wraps everything in an extra folder and adds files that aren't part of the skill. Use one of the two links above.

Skills need a plan and settings that allow them; see [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Claude Code

Either install the repository as a plugin (it has a `.claude-plugin/plugin.json` manifest and a `SKILL.md` at its root), or copy the skill by hand:

```bash
mkdir -p ~/.claude/skills/essay-review && cd ~/.claude/skills/essay-review
curl -L https://github.com/Nurelthechanger/essay-review-skill/raw/main/essay-review.zip -o skill.zip && unzip -o skill.zip && rm skill.zip
```

## What a review looks like

1. **Title** in the book's style, plus an info line (name, city, target school, prompt, draft, word count)
2. **Summary**: the applicant through an admissions officer's eyes, the essay's angle and genre, the closest admitted essay from the book, the bottom line
3. **Values, Perspective, Authenticity, Craft**: each section opens with a caps lead-in, like the book, and every claim rests on verbatim quotes from the essay
4. **Next Draft** (drafts only): a verdict, the top three revisions in priority order, and a word-count plan. Drafts also get "To push further" notes in each section and line edits under Craft
5. **Exercise**: reflective questions that send the student back to their own life for material

Two modes:

- **Feedback** (default): for drafts, with honest critique and concrete fixes.
- **Showcase**: for admitted or final essays, a pure "why it works" commentary like the book's.

Reviews are benchmarked against the book's 25 admitted essays: the skill finds the one or two closest to the essay under review and uses them to calibrate the critique and to show the student a concrete model. A glossary keeps the admissions terms (basket, Standard Strong, Pivot, MAL and so on) precise.

The skill reviews; it doesn't ghostwrite. It offers at most a phrase as an example, so the essay stays in the student's own voice.

For real examples of this review style, read the commentary that follows each of the 25 essays in *The Ivy League Playbook*; [`references/benchmark-essays.md`](references/benchmark-essays.md) gives a short card on each one.

## Usage

Paste the essay with whatever context you have, for example:

> Review this essay. Aibek, Bishkek, CS, aiming for Brown. Common App prompt 2, second draft.

Reviews are in English by default; ask for another language ("на русском") to switch. The defaults (language, mode, who "we" is) live in the **Settings** section at the top of `SKILL.md`.

## Repository layout

```
SKILL.md                         the skill's instructions
references/benchmark-essays.md   cards on the book's 25 admitted essays
references/glossary.md           admissions and writing terms
essay-review.zip                 all three files, zipped, for upload to Claude
.claude-plugin/plugin.json   plugin manifest for Claude Code
```

After editing the skill, rebuild the zip so `SKILL.md` stays at its top level:

```bash
rm -f essay-review.zip && zip -r essay-review.zip SKILL.md references
```

## Credits

The review framework (Values, Perspective, Authenticity, Craft) and format are adapted from *The Ivy League Playbook* (Athena Education, Penguin Random House India, 2024). The skill describes the approach in original wording and contains no text from the book: the benchmark cards are short summaries of the book's 25 essays, without essay text or student names, and the glossary defines its terms in our own words. To read the essays themselves, get the book. This project is not affiliated with Athena Education or Penguin Random House.

## Кратко по-русски

Скилл для Claude, который пишет ревью эссе для поступления в американские вузы по четырём критериям (Values, Perspective, Authenticity, Craft) в формате разборов из книги *The Ivy League Playbook*. Черновикам он даёт честную критику, правки по грамматике и план следующего драфта, а для поступивших эссе пишет разбор «как в книге». Каждое ревью сравнивается с одним-двумя самыми похожими эссе из 25 поступивших в книге (короткие карточки своими словами, без текста эссе), а термины берутся из глоссария.

**Установка:** скачай [essay-review.zip](https://github.com/Nurelthechanger/essay-review-skill/raw/main/essay-review.zip) (именно архив: внутри, кроме SKILL.md, лежат карточки эссе и глоссарий), затем в Claude открой **Customize > Skills** → **+** → **Create skill** → **Upload a skill** и выбери скачанный файл. Не загружай архив, который скачивается зелёной кнопкой **Code > Download ZIP**: в нём лишняя папка и лишние файлы, и Claude его не примет.
