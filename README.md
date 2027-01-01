# Update Skills

**One skill that looks after all the others.**

[![Version](https://img.shields.io/github/v/release/MarcoDeliaBot/update-skills?label=version&color=f26a1b)](https://github.com/MarcoDeliaBot/update-skills/releases/latest) [![Buy me a coffee](https://img.shields.io/badge/%E2%98%95-Buy%20me%20a%20coffee-orange)](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time)

![Your skills get old. Nobody tells you. Update Skills does. A ruler with a mark for each version: your copy at one end, today at the other, 85 versions later.](docs/images/update-skills.png)

You install a skill. Its author improves it. Nobody tells you. Update Skills does:

> Skills with a new version: 2 (brag, cold-email). To see what changes, write: update my skills

It reaches you in two ways: a notification of your computer (Windows, Mac, Linux), once for each new set of updates, and this line in every chat, as long as something is waiting. If Claude forgets to write the line, it is asked again.

On Windows the notification has buttons that work without a chat:

- **Update** (only when something can be updated from here) opens a window and installs at once every update that needs no decision. It leaves for you the copies that differ from the author's versions, those with something to know first (for example, it can download a program from the internet), and those that need their project's own installer.
- **See what changes** opens the same window and touches nothing. For each skill there is a short list of what changes, in plain words and in your language, with a button to update it. The code stays closed under "Technical details". After an update there is a button to undo it.
- **Tomorrow** closes it. From 24 hours later a new one comes, with what is waiting at that moment.

![The window: skills by project, what changes in each, and the buttons to update or undo.](docs/images/window.png)

**Update all**, at the top of the window, takes first what needs no decision. When only the others are left, the same button updates those too: you have what is good to know in front of you.

### Without asking you

In the window, tick **Update by themselves**: for everything, for the skills of one project, or for single skills. It is off until you turn it on.

- It works once a day, when you open Claude Code, and tells you what it updated. For two weeks you can read what changed and undo it.
- It takes only versions that have been public for at least 3 days.
- It never decides for you: copies that differ from the author's versions, serious signs and skills that need an installer that Update Skills does not know wait for you.

On Mac and Linux the notification has no buttons. Ask Claude to open the window of Update Skills.

The very first check takes from a few seconds to a few minutes, depending on how many skills you have. Then it explains what changes, points out what deserves a look, and updates after your yes, or by itself if you turned that on. The notice speaks 28 languages; the explanations speak yours.

## How it works

![It compares your files with every published version. It tells you in one line, in your language. You decide: with a click, or by itself if you want.](docs/images/how-it-works.png)

An example of the chat. Claude’s words change from time to time.

![Notice: skills with a new version, 2: brag and cold-email. You write: update my skills. Claude says what changes and asks. You say yes. Done, and you can undo.](docs/images/in-practice.png)

## Install

**Claude Code**

    claude plugin marketplace add MarcoDeliaBot/update-skills
    claude plugin install update-skills@update-skills

**Codex**

    codex plugin marketplace add MarcoDeliaBot/update-skills
    codex plugin add update-skills@update-skills

The next time you open Codex it asks about two hooks: choose to trust them, or there is no notice. Tried with Codex 0.160.1.

**Cursor**

    git clone https://github.com/MarcoDeliaBot/update-skills ~/.cursor/plugins/local/update-skills

Then restart Cursor. This part follows Cursor's documentation but has not been tried in the real program yet: if something is wrong, please open an issue.

One installation is enough to check the skills of all three programs.

It needs Python 3.9+ and git. No accounts, no keys, no other packages.

## What it does differently

- **It recognises skills copied by hand.** It compares the files with the whole published history of the project, so it can tell which version you have even if nobody wrote it down.
- **It covers Claude Code, Codex and Cursor:** hand-copied skills, `npx skills`, `gh skill`, git clones, plugins, and skills synced from claude.ai.
- **It does not trust copies.** Anybody can republish a known skill and change it later. An origin found by searching is never used without your yes.
- **You get the version you saw.** The update installs exactly the version you were shown, even if the author publishes another one a minute later.
- **It keeps your own changes.** They are merged; if they collide with the author's, nothing is touched.
- **It undoes without copies on your disk.** The previous version is downloaded again.
- **No news, no tokens.** A small program looks once a day in the background. Claude hears about it only when there is something new, in one line.

![Your own changes stay. In the updated skill, the line you wrote is kept and the author’s new line is added.](docs/images/your-changes-stay.png)

## How it compares

✅ yes · 🟡 in part · ❌ no · – their page does not say

| | **Update Skills** | [agent-skills-updater](https://github.com/choonhows/agent-skills-updater) | [skill-updates](https://github.com/thiagosoeiro/skills) | [skill-check](https://github.com/louis8408/skill-check) | [skill-update](https://github.com/kjhk3082/skill-update) | [skills-manager](https://github.com/shenysun/skills-manager) | [skills-updater](https://github.com/yizhiyanhua-ai/skills-updater) | [npx<br>skills](https://github.com/vercel-labs/skills) | [gh<br>skill](https://cli.github.com/manual/gh_skill_update) |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Tells you | ✅ | 🟡 | ✅ | ✅ | ❌ | – | – | ❌ | ❌ |
| Computer notification | ✅ | ✅ | ❌ | ❌ | ❌ | – | – | ❌ | ❌ |
| With buttons | ✅² | – | ❌ | ❌ | ❌ | – | – | ❌ | ❌ |
| Finds lost origins | ✅ | ✅ | 🟡 | 🟡 | ❌ | 🟡 | – | ❌ | 🟡 |
| Checks plugins | ✅ | – | ✅ | – | ✅ | – | ✅ | – | – |
| Shows changes | ✅ | ✅ | ❌ | ❌ | 🟡 | – | 🟡 | – | 🟡 |
| Points out risks | ✅ | 🟡 | ❌ | – | ❌ | ✅ | – | – | – |
| Updates | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Updates by itself | ✅ | 🟡 | ❌ | ❌ | – | – | – | ❌ | ❌ |
| Keeps your edits | ✅ | 🟡 | – | – | 🟡 | – | ✅ | ❌ | – |
| Can go back | ✅ | 🟡 | – | – | ✅ | ✅ | – | – | – |
| Programs covered | 3¹ | 6 | 1 | 2 | 60+ | 70+ | 1 | 70+ | 6 |
| Installs new ones | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | 🟡 | ✅ | ✅ |

¹ Claude Code, Codex and Cursor. Cursor follows its documentation and has not been tried in the real program yet. ² On Windows.

"Finds lost origins": for skills copied by hand, where nobody wrote down where they come from.

What 🟡 means, project by project:

- **agent-skills-updater:** its daily timer is ready only on Linux, and leaves new scripts to you; it lists new scripts, not other risks; a skill you edited is left as it is; it keeps backups, to be put back by hand.
- **skill-updates:** it can propose where a skill comes from, and you approve it.
- **skill-check:** it compares hand-copied skills only if their source is written inside.
- **skill-update:** it shows how many files change, not which text; an edited skill is backed up and then replaced, or left alone if you ask.
- **skills-manager:** it recovers origins from lock files, or with the help of your agent.
- **skills-updater:** it shows how many versions behind you are; it recommends skills to install.
- **gh skill:** it asks you where a hand-copied skill comes from; it lists the skills to update, not what changes in them.

Checked on 31 December 2026. We ran Update Skills, `npx skills` and skills-updater; the others are judged by their own pages. If something is wrong or has changed, please open an issue: we will correct it.

## What it cannot do

- It cannot find a skill that was never published.
- The signs it reports (new programs, network use, hidden text, access to keys...) are reasons to look, not a verdict. No signs does not mean safe.
- Skills in your claude.ai account cannot be replaced from a computer: it prepares the file, you upload it.
- `gh skill`, git clones and plugins are updated by their own program, which installs the latest version.
- On Windows the notification needs an entry in the Start menu, "Update Skills for Claude", which also opens the window. Its buttons need one entry in your user's registry, `HKCU\Software\Classes\update-skills`. Both stay there if you remove the plugin: delete them by hand. `UPDATE_SKILLS_POPUP=off` turns the notification off.
- Cursor's own marketplace plugins are not checked: Cursor does not say where it keeps them.
- This is an independent project, not made by Anthropic, OpenAI or Cursor.

## What leaves your computer

- Requests to the git servers your skills come from.
- When you open the window, the public differences between your version and the new one go to your own Claude Code, which explains them in your language (model Haiku, no tools). It uses a little of your Claude plan, once for each new version. `UPDATE_SKILLS_EXPLAIN=off` shows the author's own titles instead.
- Only when you ask to find a lost origin, the skill's name also goes to the skills.sh search.

The window is served by your computer to itself, at an address with a secret that changes each time. It closes by itself when you leave it.

## For authors

One line in your `SKILL.md` lets every copy of Update Skills find your updates, however the skill was copied:

    metadata:
      source: https://github.com/OWNER/REPOSITORY

## Tests

    python -m unittest discover -s tests

## Support

If this saved you time, you can [buy me a coffee ☕](https://github.com/sponsors/MarcoDeliaBot?frequency=one-time).

## License

MIT
