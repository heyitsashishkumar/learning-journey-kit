# Learning Journey Kit

**Give your AI assistant a memory of your Salesforce learning journey.**

Every chat with an AI starts empty. It doesn't know what you learned yesterday, where you got stuck, or how you like things explained. This kit is a folder of plain text files that your AI reads at the start of every session and keeps up to date as you learn. Six months from now, that folder is the story of how you learned Salesforce, written as it happened.

It goes with the **Freestyle Cyber Hub** video *How to Use AI as a Beginner Salesforce Developer*.

## What's inside

```
my-salesforce-journey/
  AGENTS.md              "Read the session protocol first." (Copilot and Antigravity read this)
  CLAUDE.md              The same, for Claude Code
  .claude/settings.json  Turns off Claude Code's own memory here, so it uses your files instead
  SESSION_PROTOCOL.md    What the AI does at the start, during and at the end of every session
  .github/skills/
    about-me/            Your goal, what you know, how you like things explained, your level on ten areas
    journey-log/         One line per session: what you did, learned, got stuck on, and what's next
    todo/                Next steps, questions for your lead, and reviews with dates
    my-loops/            Traps you fell into and the way out, plus 24 common ones
    notes/               What you learned, in your own words, one file per topic
    ticket-to-done/      Seven steps from a ticket to Done: questions, options, sandbox, test, review, release, show
  prompts/               The set-up prompt, and one for chats that can't open files
  projects/              Your practice Salesforce projects
```

The AI fills these in with you, so you never start from a blank page.

## Which AI tools

| Tool | What it reads |
|---|---|
| GitHub Copilot in VS Code (agent mode) | `AGENTS.md`, and finds the skills in `.github/skills/` |
| Google Antigravity | `AGENTS.md` |
| Claude Code | `CLAUDE.md` |
| Any chat that can't open your files | What you paste in: see [prompts/chat-only.md](prompts/chat-only.md) |

All of them end up reading the same files, so your memory goes wherever you go. Plans and free limits change often: check each tool's own pricing page.

## Set it up

### With GitHub's template button (recommended)

1. Sign in to GitHub. At the top of this page, click **Use this template**, then **Create a new repository**.
2. Name it `my-salesforce-journey` and choose **Private**. It's about you, so keep it private.
3. Clone it and open the folder in VS Code, Antigravity or Claude Code.
4. In the AI chat, type **Start my session**. The AI sees that your about-me file is empty and interviews you to fill it in.

### With one prompt

Make an empty folder, open it in your AI tool, and paste the prompt from [prompts/set-up.md](prompts/set-up.md). It copies the kit in and starts the interview. Later, ask the AI to help you put the folder on GitHub as a private repo.

### With a chat that can't open files

Follow [prompts/chat-only.md](prompts/chat-only.md): you paste your files in at the start, and paste the changes back at the end.

## Every day

- **Start:** "Start my session." The AI tells you what you did last time, quizzes you on anything due for review, and suggests a next step.
- **A ticket or task:** "Here's my ticket: …" The AI follows the seven steps, and asks you questions before it writes any code.
- **Stuck:** when the same error comes back twice, the AI stops and says "We're in a loop", then helps you find a different way in.
- **End:** "End my session." The AI asks you two or three questions on today's topic, writes your log line, plans your reviews, and offers to commit and push.

## Stay safe

- Keep your repo **private**.
- Never put passwords, security tokens, login URLs, keys, or a customer's or an employer's data into these files or into any chat.
- At work, your company's AI policy comes first. Write "my company", not its name, and keep work code out of this folder.
- The AI can be wrong. The kit makes it check its work, but you're the one who has to know. **The AI can write it. You have to know if it's right.**

## Make it yours

They're your files, so change anything. To add a skill, make a folder in `.github/skills/` with a `SKILL.md` file in it, and add a row for it to the table at the top of `SESSION_PROTOCOL.md`.

## Licence

MIT: see [LICENSE](LICENSE). Salesforce is a trademark of Salesforce, Inc. This kit isn't made or endorsed by Salesforce.
