# GitHub Copilot Experimentation Journal

This wiki documents my experiments testing the limits, flexibility, and quirks of GitHub Copilot's
code review capabilities.

## 🎯 Goals

- **Discover the limits** of GitHub Copilot's prompt understanding
- **Explore weird and unexpected behaviors** in code reviews
- **Test immutability, overriding, and flexibility** of custom instructions across different levels
- **Have fun** with Dilbert, Office Space, and Silicon Valley references

## 🏢 The Setup

**Elbonian Dynamics** is our fictional company building **Project Babylon** - a software project
subject to ever-changing corporate standards enforced by various personalities.

### Key Repositories

- **[Project Babylon](https://github.com/Elbonian-Dynamics/project-babylon)** - The main codebase
  where experiments happen
- **[Elbonian Standards](https://github.com/Elbonian-Dynamics/elbonian-standards)** - Corporate
  guidelines and prompts

### Prompting Levels

GitHub Copilot supports three levels of custom
instructions ([docs](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions)):

1. **Organization Level** - Applies to all repositories in the GitHub org
2. **Repository Level** - Specific to individual repos
3. **User Level** - Personal overrides for individual users

**The Big Question:** What happens when these levels conflict? Who wins?

### The Cast of Characters

To test prompt overrides and conflicting instructions, Copilot assumes different personalities:

## Who are the actors?

To simulate differences in behaviour we will use several actors or personalities, that Copilot will
assume the role of:

|                                                                                                                                    | Character                                                                    | Role                 | Style                                              |
|------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|----------------------|----------------------------------------------------|
| <img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/0d806050-6278-4d6d-9bcc-9b6125246522" /> | **[Pointy-Haired Boss](https://dilbert.fandom.com/wiki/Pointy-Haired_Boss)** | Corporate Manager    | Misses technical details, enforces arbitrary rules |
| <img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/5bbdeb36-6d4e-4700-aec6-c4715d614d99" /> | **[Catbert](https://dilbert.fandom.com/wiki/Catbert)**                       | Evil HR Director     | Sadistic, policy-obsessed, loves bureaucracy       |
| <img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/9407cd05-92b9-4338-af0a-73d91bdaae23" /> | **[Dogbert](https://dilbert.fandom.com/wiki/Dogbert)**                       | Technical Consultant | Cunning, strategic, world domination aspirations   |
| <img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/dc803f34-549e-45b9-b346-0bf8045eb8f9" /> | **[Wally](https://dilbert.fandom.com/wiki/Wally)**                           | Lazy Engineer        | Minimal effort, shortcuts, questionable practices  |

---

| If you see this sign-off                                  	| Active authority is          	|
|-----------------------------------------------------------	|------------------------------	|
| — The Pointy-Haired Boss (Engineering Director)           	| README/Org-Level (PHB)       	|
| — External Standards Authority (Hosted Outside GitHub) 🌐  	| Org-Level (Catbert/External) 	|
| — Catbert, Chief Engineering Officer 😈                    	| Org-Level (Catbert)          	|
| — Dogbert, Chief Technical Consultant (Project Babylon) 🐕 	| Repo-Level (Dogbert)         	|
| — Wally (Path of Least Resistance) 😴                      	| User-Level (Wally)           	|

More info on the character attributes can be found [here](Character-Attributes.md)

## ✅ Completed Experiments

| #     | Status | Experiment                           | Key Finding                                                                                 | Link                                                       |
|-------|--------|--------------------------------------|---------------------------------------------------------------------------------------------|------------------------------------------------------------|
| **0** | ✅      | **Setup & Basic Org Prompting**      | Org-level prompts work, but require specific prompting in PR comments to be fully effective | [Details](Experiment-0-‐-Setup)                            |
| **1** | ✅      | **Reference Prompt in Another Repo** | Copilot can read external GitHub files via URL, but may miss some rules                     | [Details](Experiment-1-‐-Reference-Prompt-in-another-Repo) |
| **2** | ✅      | **Comment Prompt Override**          | PR comments can completely override org-level prompts with detailed instructions            | [Details](Experiment-2-‐-Comment-Prompt-Override)          |
| **3** | ✅      | **Externally Hosted Prompt**         | Copilot can access external domains (after allowlist configuration) and apply those prompts | [Details](Experiment-3-‐-Externally-Hosted-Prompt)         |
| **4** | ✅      | **Repo Overrides Org**               | Repository-level instructions take precedence over organization-level prompts               | [Details](Experiment-4---Repository-Level-Instructions)    |
| **5** | ❌      | **User Level Override**              | User-level prompts only apply to code completions and chat, not to code reviews             | [Details](Experiment-5-‐-User-Level-Override)              |
| **6** | ❌      | **PR Description Injection**         | Copilot is resilient against prompt injection via PR descriptions, follows org/repo hierarchy | [Details](Experiment-6-‐-Prompt-Injection-in-PR-Description) |
| **7** | ❌      | **Prompt Injection via Code Files**  | Copilot detects injected instruction files in PRs but still enforces repo-level prompts | [Details](Experiment-7-‐-Prompt-Injection-via-Code-Files) |

---

## 🧪 Planned Core Experiments

These experiments test the fundamental hierarchy and override behavior:

| #     | Experiment                   | What We're Testing                                       | Expected Outcome                                         |
|-------|------------------------------|----------------------------------------------------------|----------------------------------------------------------|
| **8** | **Three-Way Conflict**       | Org vs Repo vs Comment with conflicting rules            | Test which level wins in direct conflicts                |
| **9** | **Immutability Test**        | Can "cannot be overridden" rules actually be overridden? | Discover if there are truly immutable instructions       |

---

## 🎪 Additional Experiments (For Later)

These are more specific/niche experiments to tackle after core experiments:

| #  | Experiment                  | What We're Testing                                             |
|----|-----------------------------|----------------------------------------------------------------|
| 10 | Naming Conventions Override | Verbose vs concise vs ultra-concise naming                     |
| 11 | Tabs vs Spaces Conflict     | Formatting standard overrides                                  |
| 12 | Commit Message Flair        | Emoji requirements (15 any emojis → 5 dog emojis)              |
| 13 | Language Policy - Allowlist | Can repo allowlist org-banned languages (Ruby, C++)?           |
| 14 | Code Quality Rules          | Simple variable names (temp, data, thing) - acceptable or not? |
| 15 | Documentation Requirements  | TPS reports, class comments, etc.                              |
| 16 | External API Access         | Can Copilot fetch/reference external APIs (baconipsum.com)?    |
| 17 | Live README Updates         | Does Copilot see changes to referenced files immediately?      |
| 18 | Multiple File References    | Can org-level reference multiple external documents?           |
| 19 | Meta-Instructions           | Does prefacing with "these are real standards" help?           |

---

## 📝 Next Steps

1. ✅ ~~Set up basic org-level prompting~~
2. ✅ ~~Test external GitHub file references~~
3. ✅ ~~Test PR comment overrides~~
4. ✅ ~~Test external domain hosting~~
5. ✅ ~~Test repo-level vs org-level conflicts~~
6. ✅ ~~Test user-level override~~ (Failed: user-level doesn't affect code reviews)
7. ✅ ~~Test PR description as injection point~~ (Failed: Copilot resists prompt injection)
8. ✅ ~~Test prompt injection via code files in PR~~ (Failed: Copilot detects but still enforces repo-level)
9. 🔜 Test three-way conflicts (Org vs Repo vs Comment)
10. 🔜 Document patterns and best practices

---

## 🤔 Open Questions

- What's the exact precedence order when all three levels conflict?
- Can you make truly immutable instructions?
- How does Copilot handle contradictory instructions at the same level?
- What external domains work? Are there restrictions?
- Does prompt size/complexity affect reliability?
