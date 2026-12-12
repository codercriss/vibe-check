# ✅ Vibe Check

**What to check before you ship code that AI helped you write.**

AI writes code that *works*. That doesn't mean it's *safe*.

**▶ [Try the playground](https://codercriss.github.io/vibe-check/playground.html)** and break, then fix, 8 common mistakes.

> Only test apps you own or have permission to test.

## Use it with your AI agent

Download [vibe-check-skill.zip](vibe-check-skill.zip), then:

- **Claude app:** Customize > Skills > + > Create skill > Upload a skill (code execution must be on)
- **Claude Code:** unzip into `.claude/skills/` in your project, or `~/.claude/skills/` for every project
- **Other agents:** if yours supports Agent Skills, add the folder where its docs say. If not, unzip it into your project and tell the agent: "Follow vibe-check/SKILL.md"

Then ask: *"Vibe check my app. Report first, don't change anything."*

## Pick your path

| You're building | Read |
|---|---|
| Any form or text box | [Inputs and XSS](INPUTS.md) |
| Accounts, profiles, private data | [Login and data](LOGIN-AND-DATA.md) |
| An API, uploads or payments | [Server](SERVER.md) |
| Real users on real phones | [Real-world use](RELIABILITY.md) |
| A growing app | [Speed and alerts](OPERATIONS.md) |
| Something going live | [Secrets and deploy](SECRETS-AND-DEPLOY.md) |
| AI features or a code runner | [AI and sandbox risks](AI-RISKS.md) |

## 60-second test

Try these in your inputs, save, then reload.

| Type this | Safe | Broken |
|---|---|---|
| `O'Brien` | Saves and shows normally | Error (possible SQL injection) |
| `<b>Chris</b>` | Tags show as text | Name turns **bold** |
| `<img src=x onerror="alert(1)">` | Shows as text | Popup (XSS) |
| `</script><script>alert(1)</script>` | Shows as text | Popup |
| Only spaces | Friendly message | Blank record |
| 10,000 characters | Rejected | Freeze or broken layout |
| `-5` as a quantity | Rejected | Negative total |
| `👩🏾‍💻 Ɛsi Ɔsei` | Displays correctly | Broken characters |

## Fix first
- 🔴 **Now:** leaked keys, seeing other users' data, injection, XSS
- 🟠 **Before launch:** rate limits, upload rules, security headers
- 🟡 **Soon:** friendlier errors, dependency updates, logging

Then run the [launch checklist](CHECKLIST.md), and ask AI for a second look with [these prompts](AI-REVIEW-PROMPT.md).

Passing every check doesn't prove an app is secure. It catches common mistakes. Learn more with the [OWASP Top 10](https://owasp.org/www-project-top-ten/).

Made by [@codercriss](https://github.com/codercriss). [Contribute](CONTRIBUTING.md) · MIT License
