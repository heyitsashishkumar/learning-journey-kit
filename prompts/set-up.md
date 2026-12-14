# The set-up prompt

Make an empty folder, for example `my-salesforce-journey`. Open it in VS Code (with GitHub Copilot in agent mode), in Antigravity, or start Claude Code in it. Then paste this into the chat:

```
Set up my Salesforce learning journey in this folder, from the starter kit at
https://github.com/heyitsashishkumar/learning-journey-kit

1. Check that this folder is empty. If it isn't, stop and ask me what to do.
2. Copy the kit's files here with:
   git clone https://github.com/heyitsashishkumar/learning-journey-kit .
   Then run: git remote rename origin kit
   That keeps the name "origin" free for my own private repo later.
   If git isn't installed, help me install it, or download the kit's ZIP from GitHub and unzip it here.
3. Read SESSION_PROTOCOL.md and follow it. My about-me file isn't filled in yet, so start my first-session interview.

Before each command, tell me in one line what it does, and wait for my OK.
```

From the next chat on, just say **Start my session**.
