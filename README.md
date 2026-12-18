# AlphaTechnicians Skills

Public skills for Claude Code and other coding agents, laid out as a **Home Repo + plugin marketplace** you can copy.

## The pattern

1. **Write once, in git.** Every skill has exactly one copy, in one of:
   - a project repo (skills only that project uses)
   - a private home repo (personal, cross-project skills)
   - a public skills repo like this one (generic skills worth sharing)

   The tool's user folder (`~/.claude/skills` etc.) holds nothing original, only installed or linked copies.
2. **Publish a catalog.** `.claude-plugin/marketplace.json` lists the plugins; each skill lives in `plugins/<name>/skills/<name>/SKILL.md`.
3. **Install on each machine.** Register the marketplace once per machine, install what you need, and turn on auto-update (it is off by default for your own marketplaces).
4. **Use it in any project**, with any agent.
5. **Need a local tweak?** Write `.agents/overrides/<skill>.md` in that project (see [`examples/my-project`](./examples/my-project/.agents/overrides/youtube-to-article.md)). Shared skills stay read-only; git keeps the audit trail.
6. **Same tweak in three projects?** Promote it into the shared skill on purpose.

## Prompts

Copy-paste prompts from our articles live in [`prompts/`](./prompts/).

## Install

Claude Code:

```
/plugin marketplace add AlphaTechnicians/skills
/plugin install youtube-to-article@alphatechnicians
```

Other agents:

```bash
npx skills@latest add AlphaTechnicians/skills
```

## Use as a template

Copy this layout into your own (private) home repo, rename `"name"` in `.claude-plugin/marketplace.json` to something distinctive, and add one folder per skill under `plugins/`.

```
.claude-plugin/marketplace.json
plugins/<skill>/.claude-plugin/plugin.json
plugins/<skill>/skills/<skill>/SKILL.md
```

## Skills

| Skill | What it does |
|---|---|
| [youtube-to-article](./plugins/youtube-to-article/skills/youtube-to-article/SKILL.md) | Turn a YouTube video into a long-form article with timestamped screenshots and code demos (instructions in Traditional Chinese) |

Credit: the Home Repo idea comes from [Matt Pocock](https://www.aihero.dev/the-home-repo-pattern). Plugin docs: https://code.claude.com/docs/en/discover-plugins

---

## 中文說明

給 Claude Code 與其他 coding agent 用的公開 skills，同時是一份可以照抄的 Home Repo + plugin marketplace 範本。

- 每個 skill 只有一份，放在 git。
- 專案專屬的調整寫在該專案的 `.agents/overrides/<skill 名稱>.md`，共用 skill 不因單一專案修改；衝突時以覆寫檔為準。
- 同一個覆寫出現在三個專案，才有意識地升級進共用 skill。
