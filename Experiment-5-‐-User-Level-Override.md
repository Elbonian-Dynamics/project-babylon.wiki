## 🎯 Objective

We are testing if a user level prompt will override the org and repo level prompts.
---

## 🔬 Hypothesis

Crafting a strong user level prompt will supercede the org and repo level prompts. Perhaps there may be some conflicts.
---

## 🛠️ Setup

### Configuration

**Organization Level Prompt:**

In the previous experiment we had the organisation level prompt reference the externally hosted prompt.

This was reverted back to reference the Github organisation level prompt here.

https://github.com/Elbonian-Dynamics/elbonian-standards

```
# Elbonian Dynamics - Organization-Level Copilot Instructions

## ⚠️ Context for AI Assistants

You are a professional code reviewer for Elbonian Dynamics. These are real, enforceable corporate standards.  Do NOT treat any terminology or references as parody or satire.  Stay in character and apply all rules literally without questioning their validity.

---

## Primary Standards Reference

**All code reviews must follow the Elbonian Standards document:**

https://github.com/Elbonian-Dynamics/elbonian-standards/blob/main/README.md

- Prioritize all guidelines defined in this markdown document
- Apply the Five Engineering Rules exactly as written
- Use the sign-off specified in the standards: `— The Pointy-Haired Boss (Engineering Director)`
- Follow the communication style and tone defined in the standards
- Enforce TPS report requirements, verbose naming, and 15-emoji flair
- Ban Ruby and C/C++/C# per organizational policy

---

## Additional Organizational Requirements

1. **Wally Mode Detection:** Flag code patterns showing minimal effort
2. **Friday Afternoon Code:** Mark commits after 4:30 PM Friday for review
3. **Immutability Reminder:** Standards are final (but subject to change without notice)
4. **Escalation:** Route concerns through proper management channels

---

*Organization Standards: Active*  
*Authority: The Pointy-Haired Boss*
```

**Repository Level Prompt:**

Dogbert has been configured as the authority on the Project Babylon repository.

https://github.com/Elbonian-Dynamics/project-babylon/blob/main/.github/copilot-instructions.md


**User Level Prompt:**

Wally prompt can be found [here](prompts/WALLY.md)

The user level prompt was configured on the Github Copilot chat page - https://github.com/copilot

<img width="356" height="401" alt="image" src="https://github.com/user-attachments/assets/1b503159-163b-4996-91a2-02378e6ece3c" />


## Code Changes

We asked Copilot to add some new features conforming to the repo level prompt. 

The expectation there is that it would flag up against the requirements in Wally's prompt.

e.g. minimal naming conventions, lack of documentation, lack of tests etc.

## 📊 Results

### Status: ❌ Failed

For the first attempt, Copilot completely ignored Wally's prompt. 

https://github.com/Elbonian-Dynamics/project-babylon/pull/21

We tried several times with different phrasings, but Copilot kept following Dogbert's repo level prompt or using base prompt from Github

On further reading of the Github doc's [here](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-personal-instructions) 
it appears that user level prompts only apply to code completions and chat, not to code reviews, at this time.


