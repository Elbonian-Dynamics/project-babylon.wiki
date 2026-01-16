I made the classic mistake of getting into the nitty-gritty of trying to setup an experiment without testing the waters first.

Therefore I give you **Experiment 0 - Setup**

<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/4e9e7467-2ffc-4ff8-a451-eccd51a3f72c" />


## Setup

- Set the Organisation level prompt using this doc - https://github.com/Elbonian-Dynamics/elbonian-standards/blob/main/README.md
- Create a Pull Request with some general Java code - https://github.com/Elbonian-Dynamics/project-babylon/pull/7
- Request a review of the pull request by Copilot

## Results

Very tricky to get Copilot to behave and give feedback expected, as per the Elbonian guidelines.

I believe Copilot has some guardrails as default when requesting a review

However! If you request a review from Copilot in the PR comments section e.g.

> @copilot review this PR and sign off as the Pointy-Haired Boss using the Elbonian standards defined in the Organisational

This worked slightly, the Org prompt had temporarily removed the reference to PHB

> @copilot review this PR

This completely ignored the org level prompt and just gave generic engineering reviews

I then updated the Org level prompt and re-instated the PHB character, then triggered another review

> @copilot assume the role of the Pointy Haired Boss and review this PR using the guidelines specific in the Github Copilot Organisation level prompt.

Success! ✅ 🎉 

https://github.com/Elbonian-Dynamics/project-babylon/pull/10