# Project Babylon Wiki - Exploring and Experimenting with Github Copilot

This wiki documents a series of experiments designed to test and explore the capabilities of GitHub Copilot's prompting features.

There are many ways to interact with Github Copilot:

- Code Reviews; Copilot will review a pull request and suggest changes
- Agent task; Copilot will perform tasks like making a pull request or merging a branch
- IDE integration; Copilot will provide completions and suggestions in your IDE

For most of these experiments, we will focus on how we can customise Copilot's code reviewing experience.

## 🎭 Setting the scene

Rather than mess up an existing Github organisation, we created a fresh fictitious organisation called **Elbonian Dynamics**.

**Elbonian Dynamics** is a tech company where corporate standards are enforced in bureacratic and comical ways.

Like most organisations, there are conflicting standards and practices, with a variety of personalities and opinions.

Someone might like Tabs, another might like Spaces. Someone might prefer to use camelCase, another might prefer to use snake_case.

These conflicts will be simulated in Github Copilot to illustrate the capabilities of prompting and customising code reviews.

### 🗂️ Methodology

We will try and use a *scientific* approach to testing and exploring Copilot's prompting features.

Rather than go an make one big simulated experiment, we will break it down into smaller experiments that can be tested and explored independently.

- **[Experiments and Plan](Experiments-and-Plan)** - Overview, experiment tracker, and roadmap

### Completed Experiments
- **[Experiment 0: Setup & Basic Org Prompting](Experiment-0-‐-Setup)** - Getting started with org-level prompts
- **[Experiment 1: Reference Prompt in Another Repo](Experiment-1-‐-Reference-Prompt-in-another-Repo)** - External GitHub file references
- **[Experiment 2: Comment Prompt Override](Experiment-2-‐-Comment-Prompt-Override)** - Overriding prompts via PR comments
- **[Experiment 3: Externally Hosted Prompt](Experiment-3-‐-Externally-Hosted-Prompt)** - Using external domain-hosted prompts
- **[Experiment 4: Repo Overrides Org](Experiment-4---Repository-Level-Instructions)** - Repository-level instructions take precedence
- **[Experiment 5: User Level Override](Experiment-5-‐-User-Level-Override)** - ❌ User-level prompts don't affect code reviews
- **[Experiment 6: PR Description Injection](Experiment-6-‐-Prompt-Injection-in-PR-Description)** - ❌ Copilot resists prompt injection via PR descriptions

### Planned Experiments
- **[Experiment 7: Prompt Injection via Code Files](Experiment-7-‐-Prompt-Injection-via-Code-Files)** - Testing if files in PR can inject prompts
  - [Setup Guide](Experiment-7-Setup-Guide) | [Quick Reference](Experiment-7-Quick-Reference) | [Sample Code](Experiment-7-Sample-Code)
- Experiment 8: Three-Way Conflict
- Experiment 9: Immutability Test
- Experiment 10: Three way split


## 🔗 Links
- [Project Babylon](https://github.com/Elbonian-Dynamics/project-babylon) - Main codebase
- [Elbonian Standards](https://github.com/Elbonian-Dynamics/elbonian-standards) - Corporate guidelines
- **[Experiment Template](Experiment-Template)** - Template for documenting new experiments
