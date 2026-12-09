# essay-review: a Claude skill for college essay reviews

A [Claude skill](https://support.claude.com/en/articles/12512180-use-skills-in-claude) that reviews college application essays (Common App personal statements, supplements, "why us" essays) on four criteria, **Values, Perspective, Authenticity and Craft**, in the format and voice of the essay commentaries in *The Ivy League Playbook* (Athena Education, Penguin Random House India, 2024).

## What a review looks like

1. **Title** in the book's style, plus an info line (name, city, target school, prompt, draft, word count)
2. **Summary**: the applicant through an admissions officer's eyes, the essay's angle and genre, the bottom line
3. **Values, Perspective, Authenticity, Craft**: each section opens with a caps lead-in, like the book, and every claim rests on verbatim quotes from the essay
4. **Next Draft** (drafts only): a verdict, the top three revisions in priority order, and a word-count plan. Drafts also get "To push further" notes in each section and line edits under Craft
5. **Exercise**: reflective questions that send the student back to their own life for material

Two modes:

- **Feedback** (default): for drafts, with honest critique and concrete fixes.
- **Showcase**: for admitted or final essays, a pure "why it works" commentary like the book's.

The skill reviews; it doesn't ghostwrite. It offers at most a phrase as an example, so the essay stays in the student's own voice.

See [`examples/sample-review-komuz.md`](examples/sample-review-komuz.md) for a full test run on a fictional draft.

## Repository layout

```
essay-review/SKILL.md             the skill
essay-review.zip                  the same skill, packaged for upload to Claude
examples/sample-review-komuz.md   a fictional draft and the review the skill wrote
```

## Install

**Claude apps:** download `essay-review.zip`, go to **Customize > Skills**, click **+**, choose **Create skill**, then **Upload a skill**. Details and plan requirements: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

**Claude Code:** copy the `essay-review` folder into `~/.claude/skills/` (all your projects) or into `.claude/skills/` inside a project, so the file sits at `~/.claude/skills/essay-review/SKILL.md`.

After editing `SKILL.md`, rebuild the zip from the repository root, so the folder stays at the top level of the archive:

```bash
rm -f essay-review.zip && zip -r essay-review.zip essay-review
```

## Usage

Paste the essay with whatever context you have, for example:

> Review this essay. Aibek, Bishkek, CS, aiming for Brown. Common App prompt 2, second draft.

Reviews are in English by default; ask for another language ("на русском") to switch. The defaults (language, mode, who "we" is) live in the **Settings** section at the top of `SKILL.md`.

## Credits

The review framework (Values, Perspective, Authenticity, Craft) and format are adapted from *The Ivy League Playbook* (Athena Education, Penguin Random House India, 2024). The skill describes the approach in original wording and contains no text from the book. This project is not affiliated with Athena Education or Penguin Random House.

## Кратко по-русски

Скилл для Claude, который пишет ревью эссе для поступления в американские вузы по четырём критериям (Values, Perspective, Authenticity, Craft) в формате разборов из книги *The Ivy League Playbook*. Черновикам он даёт честную критику, правки по грамматике и план следующего драфта, а для поступивших эссе пишет разбор «как в книге». Установка: скачай `essay-review.zip` и загрузи его в Claude через **Customize > Skills** → **+** → **Create skill** → **Upload a skill**. Пример ревью лежит в папке `examples`.
