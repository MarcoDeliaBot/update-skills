# Update Skills

**One skill that looks after all the others.**

You install a skill. Its author improves it. Nobody tells you. Update Skills does:

> Skills with a new version: 2 (docx, skill-creator). To see what changes, write: update my skills

The first time, the notice arrives with your second message, because the check takes from a few seconds to a few minutes, depending on how many skills you have. Then it explains what changes, points out what deserves a look, and updates only after your yes. The notice speaks 28 languages; the explanations speak yours.

## Install

    claude plugin marketplace add MarcoDeliaBot/update-skills
    claude plugin install update-skills@update-skills

It needs Python 3.9+ and git. No accounts, no keys, no other packages.

## What it does differently

- **It recognises skills copied by hand.** It compares the files with the whole published history of the project, so it can tell which version you have even if nobody wrote it down.
- **It covers what is on your computer:** hand-copied skills, `npx skills`, `gh skill`, git clones, plugins, and skills synced from claude.ai.
- **It does not trust copies.** Anybody can republish a known skill and change it later. An origin found by searching is never used without your yes.
- **You get the version you saw.** The update installs exactly the version you were shown, even if the author publishes another one a minute later.
- **It keeps your own changes.** They are merged; if they collide with the author's, nothing is touched.
- **It undoes without copies on your disk.** The previous version is downloaded again.
- **No news, no tokens.** A small program looks once a day in the background. Claude hears about it only when there is something new, in one line.

## What it cannot do

- It cannot find a skill that was never published.
- The signs it reports (new programs, network use, hidden text, access to keys...) are reasons to look, not a verdict. No signs does not mean safe.
- Skills in your claude.ai account cannot be replaced from a computer: it prepares the file, you upload it.
- `gh skill`, git clones and plugins are updated by their own program, which installs the latest version.

## What leaves your computer

Requests to the git servers your skills come from. Only when you ask to find a lost origin, the skill's name also goes to the skills.sh search. Nothing else.

## For authors

One line in your `SKILL.md` lets every copy of Update Skills find your updates, however the skill was copied:

    metadata:
      source: https://github.com/OWNER/REPOSITORY

## Tests

    python -m unittest discover -s tests

MIT License
