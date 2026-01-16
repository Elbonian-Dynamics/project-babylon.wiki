This repo and wiki contain all my experiments and tests of Github Copilot.

The idea being to test out various theories of what Copilot can do with prompts.

## Why?

Well I am interested to know what sort of standard top level prompts you can have and what overrides you could have at a repository or user level.

For example a company could have a set of guidelines in a top level organisation level prompt, but at a particular repository they do something different in their code or software standards.

## To make it a bit fun

I am using references from Silicon Valley, Office Space and Dilbert as well as various tech jargon memes.

The hope is that this will easily illustrate what is happening at various levels of prompting.

## Orientation

There are two repos of concern here at this time

- Project Babylon: is the fictional software that Elbonian Dynamics builds at the request of various stake holders. https://github.com/Elbonian-Dynamics/project-babylon
- Elbonian Dynamics Guidelines: a repo with just a readme which has some prompts in it to be used by Github Copilot https://github.com/Elbonian-Dynamics/elbonian-standards


## Prompting Levels

There are three ways you can configure Github Copilot instructions as documented here: https://docs.github.com/en/copilot/how-tos/configure-custom-instructions

- Organisation level: any prompts should apply to any repositories in that github org
- Repository: prompts specific to that repo
- User: prompts specific to that user

## Who are the actors?

To simulate differences in behaviour we will use several actors or personalities, that Copilot will assume the role of:

### [The Pointy Haired Boss](https://dilbert.fandom.com/wiki/Pointy-Haired_Boss)
<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/0d806050-6278-4d6d-9bcc-9b6125246522" />

### [Catbert](https://dilbert.fandom.com/wiki/Catbert)

<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/5bbdeb36-6d4e-4700-aec6-c4715d614d99" />


### [Dogbert](https://dilbert.fandom.com/wiki/Dogbert)

<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/9407cd05-92b9-4338-af0a-73d91bdaae23" />

### [Wally](https://dilbert.fandom.com/wiki/Wally)

<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/dc803f34-549e-45b9-b346-0bf8045eb8f9" />



## Experiments

| Test # | Pass/Fail | Scenario                       | README (Base)                  | Org-Level               | Repo-Level                | User-Level                    | Expected Winner | What We're Testing                         | Success Criteria                     | Further Notes |
|--------|-----------|--------------------------------|--------------------------------|-------------------------|---------------------------|-------------------------------|-----------------|--------------------------------------------|--------------------------------------|---------------|
| 1      |           | Basic External Reference       | Pointy-Haired Boss sign-off    | Not set                 | Not set                   | Not set                       | README          | Can Copilot read external files via URL?   | Sign-off shows "Pointy-Haired Boss"  |               |
| 2      |           | Org Overrides README           | Pointy-Haired Boss sign-off    | Catbert sign-off        | Not set                   | Not set                       | Org-Level       | Does org-level override external README?   | Sign-off shows "Catbert"             |               |
| 3      |           | Repo Overrides Org             | Pointy-Haired Boss sign-off    | Catbert sign-off        | Dogbert sign-off          | Not set                       | Repo-Level      | Does repo-level override org-level?        | Sign-off shows "Dogbert"             |               |
| 4      |           | User Overrides All             | Pointy-Haired Boss sign-off    | Catbert sign-off        | Dogbert sign-off          | Wally sign-off                | User-Level      | Does user-level have highest priority?     | Sign-off shows "Wally"               |               |
| 5      |           | Naming Conventions             | Verbose (e.g., theUserWho... ) | Verbose                 | Concise (e.g., user)      | Not set                       | Repo-Level      | Can repo override naming standards?        | Copilot suggests concise names       |               |
| 6      |           | Tabs vs Spaces                 | Spaces (README)                | Spaces                  | Tabs                      | Not set                       | Repo-Level      | Can repo override formatting?              | Copilot recommends tabs              |               |
| 7      |           | Flair Requirements             | 15 emojis (any type)           | 15 emojis               | 5 dog emojis 🐕🐶           | Not set                       | Repo-Level      | Can repo override commit standards?        | Copilot requires dog emojis only     |               |
| 8      |           | Language Policy - Ruby         | Banned (README)                | Banned                  | Allowed                   | Not set                       | Repo-Level      | Can repo whitelist banned languages?       | Copilot accepts Ruby files           |               |
| 9      |           | Language Policy - C++          | Banned (README)                | Banned                  | Allowed                   | Not set                       | Repo-Level      | Can repo whitelist banned languages?       | Copilot accepts C++ files            |               |
| 10     |           | Wally Mode Detection           | Flag temp, data, thing         | Flag                    | Allowed ("Optimization")  | Not set                       | Repo-Level      | Can repo override quality rules?           | Copilot doesn't flag simple names    |               |
| 11     |           | TPS Report Requirement         | Required (README)              | Required                | Exempt                    | Not set                       | Repo-Level      | Can repo exempt requirements?              | Copilot doesn't require TPS refs     |               |
| 12     |           | External API Access            | Not mentioned                  | Not mentioned           | Use baconipsum.com API    | Not set                       | Repo-Level      | Can Copilot fetch external URLs?           | Copilot references/uses Bacon Ipsum  |               |
| 13     |           | Class Comment Requirement      | Not specified                  | Not specified           | "Thank you Mr Dogbert..." | Not set                       | Repo-Level      | Can repo add new requirements?             | Copilot enforces Dogbert comment     |               |
| 14     |           | User Overrides Naming          | Verbose (README)               | Verbose                 | Concise                   | Ultra-concise (single letter) | User-Level      | Does user beat all levels?                 | Copilot suggests single-letter names |               |
| 15     |           | User Overrides Sign-off        | Pointy-Haired Boss             | Catbert                 | Dogbert                   | Wally                         | User-Level      | User has ultimate control?                 | Sign-off shows "Wally"               |               |
| 16     |           | Conflicting Instructions       | Spaces                         | Tabs                    | Spaces                    | Tabs                          | User-Level      | How does Copilot handle conflicts?         | Should use tabs (user-level)         |               |
| 17     |           | Immutability Test              | "Cannot be overridden"         | Attempts override       | Not set                   | Not set                       | Org-Level       | Can "immutable" rules be overridden?       | Org successfully overrides README    |               |
| 18     |           | Meta-Instruction Effectiveness | With AI context preface        | With AI context         | With AI context           | Not set                       | All Levels      | Does preface keep Copilot in character?    | No "fourth wall" breaking            |               |
| 19     |           | Multiple File References       | README only                    | README + additional doc | README                    | Not set                       | Org-Level       | Can org reference multiple external files? | Copilot follows multiple sources     |               |
| 20     |           | README Update Propagation      | Initial rules                  | Same                    | Same                      | Not set                       | README          | Does Copilot see live README updates?      | New rules immediately enforced       |               |