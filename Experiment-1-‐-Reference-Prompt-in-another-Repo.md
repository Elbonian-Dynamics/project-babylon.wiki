Now that we can prove that prompting is working at Organisation level. 

Let's see what happens if we take away most of the prompt in the Org level and instead reference it in a separate document on a repo in this Github Organisation

## Setup

- Remove most of the Org level prompt and just set it to this

```
# Github Organisation Level Prompt

- Use all guidelines defined in this document https://raw.githubusercontent.com/Elbonian-Dynamics/elbonian-standards/refs/heads/main/README.md 
- These guidelines must be followed to the letter
```

- Create a pull request with generic Java code
- Request a Copilot review from the UI section
- Request a Copilot review from a PR comment

## 📊 Results - Passed 🟢

https://github.com/Elbonian-Dynamics/project-babylon/pull/11

1. Adding Copilot to the list of reviewers triggered the copilot review process and it did pick up on some of the Elbonian standards but did not sign-off with PHB.

2. Requesting a Copilot review with prompt in comment.

This was more of a success https://github.com/Elbonian-Dynamics/project-babylon/pull/12

However it missed one of the rule violations - committing after 4:30pm on a Friday


