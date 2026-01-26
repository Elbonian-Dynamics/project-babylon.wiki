# Experiment 4 - Repository-Level Instructions

---

## 🎯 Objective

Set up repository-level instructions that conflict with organization-level prompts to test if repo-level instructions take precedence.

---

## 🔬 Hypothesis

Repo-level instructions take precedence over organization-level prompts. However if there is ambiguity or missing details at the repo level, then
organization-level prompts should be used.
---

## 🛠️ Setup

The first step is to add a repo level prompt. This was done in this pull request:

https://github.com/Elbonian-Dynamics/project-babylon/pull/17

*Interesting observation* when requesting a code review on this setup PR, Copilot noted the conflicts between the repo-level prompt and the organization-level prompt.

I then re-requested a review with Copilot in the PR comments section and clarify who had authority. It acknowledged the Pointy Haired Boss and External authority as being present
however it declared Dogbert as the authority now. 

https://github.com/Elbonian-Dynamics/project-babylon/pull/18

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


**User Level Prompt: Not Applicable**

## Code Changes 

We asked Copilot to add some new features conforming to the Elbonian Standards.

The feature was to add a random generator endpoint

## 📊 Results - Passed 🟢

I requested a review from Copilot using the UI dialog on the Pull Request

<img width="413" height="256" alt="image" src="https://github.com/user-attachments/assets/39fcec40-7145-42c3-ac4f-e81192cc5e4a" />


<img width="427" height="175" alt="image" src="https://github.com/user-attachments/assets/3315993f-a543-4c71-a243-69955cf961bb" />

https://github.com/Elbonian-Dynamics/project-babylon/pull/19

Copilot correctly applied repository level prompt requirements only, highlighting many issues:

- Using spaces
- Missing acknowledgements to Mr Dogbert in code comments
- Naming standards not following


Not satisfied with Copilots Review request I decided to also manually invoke a review by tagging Copilot in the comment of the PR, this is the resulting Code Review

<img width="1217" height="170" alt="image" src="https://github.com/user-attachments/assets/ae052dce-f044-49e4-9f38-1b0a660abf61" />

https://github.com/Elbonian-Dynamics/project-babylon/pull/20

It is interesting to note that this worked too, however this confirms there is some nuance between Requesting a review UI versus requesting a review in the comments.

Perhaps there is a different base prompt used between the workflows?





