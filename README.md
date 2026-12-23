# AI Team

A template for giving AI sessions a role, a set of rules and written steps to follow, all kept in plain Markdown files.

Long AI sessions build up useful knowledge, and then you lose it when you start a new one. With an AI team, that knowledge lives in a folder. You open a new session, say "You're the Data Specialist", and it reads the files for that role before it starts.

It works with any AI app that can read files on your computer, such as Claude Code or Codex. There's nothing to install.

## What's here

| File | What it's for |
|---|---|
| [How to Create an AI Team](How%20to%20Create%20an%20AI%20Team.md) | The guide: setting up a team, adding skills and keeping it working |
| [TEAM.md](Template/TEAM.md) | The roster, the list of skills, and how a session takes a role |
| [House Rules](Template/House%20Rules.md) | Rules every role follows: live data, accuracy, secrets, reporting |
| [Role](Template/Roles/Role%20Name.md) | A blank role: what it owns, how it judges, when to ask you |
| [Skill](Template/Skills/skill-name/SKILL.md) | Blank steps for one kind of task |
| [References](Template/References) | Shared facts, and a CSV for values that change, such as IDs and links |

## Get started

1. Select **Use this template** above, or **Code > Download ZIP**.
2. Copy everything inside `Template` into a folder called `AI Team` for your project.
3. Follow [the guide](How%20to%20Create%20an%20AI%20Team.md#set-one-up). Fill in everything in `{{double braces}}`, and start with one role and one skill.

You can also have an AI do the setup with you. The guide has [a prompt to paste in](How%20to%20Create%20an%20AI%20Team.md#have-an-ai-set-it-up).

The guide writes paths the Windows way, with `\`. On a Mac or Linux, use `/`.

If you put your filled-in copy on GitHub, keep that repository private. It will describe your own projects, files and accounts.

## License

[MIT](LICENSE)
