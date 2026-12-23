# How to Create an AI Team

An AI team is a folder of notes that tells any AI session who it is and how to do the work. You can start a new session, say "You're the Data Specialist", and not depend on an old session that remembers everything. It works with any model that can read files on your computer.

## What's in a team

| File | What it holds |
|---|---|
| `TEAM.md` | The roster, the list of skills, and how a session takes a role. Everything starts here |
| `House Rules.md` | Rules for every role: safety, accuracy, secrets, reporting |
| `Roles\` | One page per role: what it owns, how it judges, when to ask you |
| `Skills\` | One folder per kind of task, each with a `SKILL.md` of steps. Long technical detail goes in a `references` folder beside it |
| `References\` | Facts and rules that more than one skill needs, plus a `Lookup Tables` subfolder of CSV files for values that change, such as IDs and links |

Files about the project itself, such as an API reference or a `STATE.md`, stay in the project. `TEAM.md` links to them.

## Set one up

1. **List the work.** Write down the tasks the project needs again and again. If it's already running, include the ones you go back to old sessions for.
2. **Group it into roles.** Tasks belong to one role when they need the same standards, judgment and permissions. Different steps only mean different skills. Three to five roles is plenty. If two roles both search for things, separate them by whether the source is already known: pulling data from a known page belongs to the role doing the task, and finding the source is research.
3. **Copy the template.** Copy everything inside `Template` into an `AI Team` folder for the project, somewhere every AI app you use can read it. A notes folder such as an Obsidian vault works well, because you can read and edit the files yourself.
4. **Fill in `TEAM.md` and `House Rules.md`.** Replace everything in `{{double braces}}` and delete what doesn't apply. Mark roles you haven't written as "Not written yet".
5. **Write one role and one skill first.** Rename `Role Name.md` and the `skill-name` folder, and use the same skill name inside its `SKILL.md`. Pick the task you do most.
6. **Pull in what's already known, if there is anything.** Have the AI read the old sessions, its saved memories and your notes. Ask it to list anything that disagrees, so you can decide.
7. **Add the pointers** (below).
8. **Test it.** Open a new session in each app, assign the role, and ask which files it read and what the main rules are. Fix whatever it got wrong, then write the next role.

## Add a skill

**If the work has been done before**

- Have the session that knows it write the skill. It has the real steps and mistakes.
- If that session is gone, have a new one work from its notes, files and results.
- Look for scripts it kept in a temporary folder. Save one clean, tested version in the project before they're lost.

**If nobody has done the work yet**

- Write a short first version from the goal: what a finished result looks like, where the information comes from, what it may change, and when to ask you.
- Leave "Common mistakes" out. Don't guess at problems that haven't happened.
- Mark it "Draft" in `TEAM.md`. Try it on one small real job, then fix the skill from what happened. Mark it "Ready" once a job goes through without extra explaining.

**If it's already a scheduled task**

- Don't turn the scheduled prompt into the skill. A skill built that way repeats the whole run for every small request.
- List the different things you might ask for in that area, from the smallest up. Give each its own section, with a table at the top that points to the right one.
- Keep the run's dates, limits and report format in the scheduled prompt, and have it point to the skill.

**If you want to use someone else's skill**

- Read all of it first, including any scripts, and check its license. Copy only the parts you need and credit the source.
- Where it disagrees with your own standards, say which one wins.
- Test it on your best work as well as your worst. An editing skill should leave good work almost untouched.

**If the project already has a skill for it**

- Keep one copy of the steps. Move them to the team folder, and leave a short file in the project that points there.
- Leave its scripts in the project if other programs run them from that path.

**Every time**

1. Move shared rules to House Rules or a reference, and link to them.
2. Put IDs, links and other values that change in a CSV in `References\Lookup Tables`, not in the skill.
3. Update `TEAM.md` and the role file so sessions can find it.
4. Test it in a new session that isn't allowed to change anything, with a case that's easy to get wrong.
5. For work where mistakes are costly, have a second session or another model check the skill against the real code, site or data.
6. If a skill spends most of its length working around a faulty tool, fix the tool first. Then the skill can be short.
7. If a skill depends on facts from old chat sessions, look for a source every model can read, such as the project's history or database, and write a small read-only script for it.
8. For a project with a live site or scheduled jobs, find out what goes live on its own, and when. Put it in House Rules, because it changes what "save" and "push" mean.
9. If a reference can be generated from the project itself, generate it. A hand-written copy goes out of date.

## Add the pointers

Sessions don't look in the team folder unless something tells them to. Each app has one file it reads at the start of every session:

- Claude: `.claude\CLAUDE.md` in your user folder
- ChatGPT/Codex: `.codex\AGENTS.md` in your user folder

Add a section like this to both. Keep the sections for your other teams.

```markdown
# {{Project}} AI Team

{{Owner}} keeps shared AI roles and skills for {{Project}} in this file:

`{{full path to the team folder}}\TEAM.md`

When {{Owner}} assigns one of this team's roles, names one of its skills, or asks about the {{Project}} AI team, read `TEAM.md` first and follow it. It works from any project folder. For other work, ignore this section.
```

If two teams have a role with the same name, say which team you mean: "You're the [project] Data Specialist."

ChatGPT or Claude on the web, on a phone or in the cloud can't read these files. Paste or upload them there.

## Have an AI set it up

Paste this into a new session:

```text
Set up an AI team for [project]. Read
[path to this folder]\How to Create an AI Team.md
and follow it, using the files in the Template folder next to it.

The team folder should be: [path]
The project is in: [path]
The work it needs to do is: [list]

First look at any notes and past sessions for this project. If there aren't any, ask me what the
work should produce. Then suggest the roles and
skills, and wait for my yes before you write anything. Start with one role and one skill.
List anything in my notes that disagrees so I can decide.
```

## Keep it working

- Each rule lives in one place. Other files link to it.
- Keep a role to about a page. If it grows, move the steps into a skill.
- Write a rule because something went wrong or you made a decision, not just in case.
- When you correct a session on something that will come up again, ask it to add the rule to the team files.
- When you improve how one team is set up, update this guide and the template too, leaving out project details.
- Never put passwords or keys in these files. Say where they're kept.
- Before you share any of these files, search them for names, file paths, account IDs and links.
- Keep scripts in the project. The skill says which one to run.
- For a script that changes something live, have it print its plan and a code, and require that code to run it. If anything changes, the code changes, so a yes only covers what was shown.
- If the team folder is in OneDrive, set it to "Always keep on this device".
- If a skill needs different permissions or standards from the rest of its role, make it a new role.
