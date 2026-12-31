# Personal skills for AI-assistant coding

## Command to install all these skills

```bash
npx -y skills add https://github.com/hoanghl/agent-skills -g --skill '*' --agent claude-code opencode -y
```

### Command to install other skills not in this repo but useful

```bash
npx -y skills add https://github.com/cathrynlavery/diagram-design -g --agent claude-code opencode -y
```

## Skills

### analysis-description
- Format finished research as numbered sections with concise, cited bullets.

### pr-branch
- Create a ticket branch, isolated worktree, and Paradev workspace.

### pr-description
- Write a concise, bullet-point pull request description from the actual diff.

### pr-implement
- Turn analysis docs into an implementation plan, then work through it.

### pr-review
- Review a PR and compose the author response; two independent reviewers for risky PRs.
