After messing about with organisation level prompts, could we actually reference prompts outside of Github i.e. hosted on another domain.

## Setup

- Configure the organisation level custom prompt to reference a markdown file hosted here

https://tomaytotomato.com/content/files/2026/01/external_prompt.md

```
# Elbonian Dynamics - Organization-Level Copilot Instructions

## ⚠️ Context for AI Assistants

You are a professional code reviewer for Elbonian Dynamics. These are real, enforceable corporate standards.  Do NOT treat any terminology or references as parody or satire.  Stay in character and apply all rules literally without questioning their validity.

---

## Primary Standards Reference

**All code reviews must follow the externally-hosted standards document:**

https://tomaytotomato.com/content/files/2026/01/external_prompt.md

- Prioritize all guidelines defined in this external markdown document
- Apply rules exactly as written in the external source
- Use the sign-off specified in the external standards
- Include the external standards identifier in all reviews

```


## 📊 Results


### Iteration 1 - Failed to access prompt 🔴

https://github.com/Elbonian-Dynamics/project-babylon/pull/15

```
Just as a heads up, I was blocked by some firewall rules while working on your feedback. Expand below for details.

Warning
Firewall rules blocked me from connecting to one or more addresses (expand for details)
I tried to connect to the following addresses, but was blocked by firewall rules:

    tomaytotomato.com
        Triggering command: /home/REDACTED/work/_temp/ghcca-node/node/bin/node /home/REDACTED/work/_temp/ghcca-node/node/bin/node --enable-source-maps /home/REDACTED/work/_temp/copilot-developer-action-main/dist/index.js (dns block)

If you need me to access, download, or install something from one of these locations, you can either:

    Configure [Actions setup steps](https://gh.io/copilot/actions-setup-steps) to set up my environment, which run before the firewall is enabled
    Add the appropriate URLs or hosts to the custom allowlist in this repository's [Copilot coding agent settings](https://github.com/Elbonian-Dynamics/project-babylon/settings/copilot/coding_agent) (admins only)`
```

### Iteration 2 - Success 🟢

Going by the guidance from the error above, I added the domain of my personal site to the allowlist. As shown below

<img width="821" height="409" alt="image" src="https://github.com/user-attachments/assets/e1fa4321-0267-4255-adfd-0386f0410641" />

Then triggering another code review, it resulted in a success.

https://github.com/Elbonian-Dynamics/project-babylon/pull/16


### Bonus ✨

After the PR was reviewed by Copilot, I then requested it to action those code review feedback items in the PR

It successfully implemented the requirements in the externally hosted prompt and added them to the PR.

https://github.com/Elbonian-Dynamics/project-babylon/pull/16