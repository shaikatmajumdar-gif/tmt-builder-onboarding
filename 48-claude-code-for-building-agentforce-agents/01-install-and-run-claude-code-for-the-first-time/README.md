# Install and Run Claude Code for the First Time

> [!NOTE]
>
> Section 1 of 3 · Module [Claude Code for Building Agentforce Agents](https://trailhead.salesforce.com/content/employee/modules/claude-code-for-building-agentforce-agents) · original page: [Install and Run Claude Code for the First Time](https://trailhead.salesforce.com/content/employee/modules/claude-code-for-building-agentforce-agents/install-and-run-claude-code-for-the-first-time)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Claude Code as used in the Agentforce vibe-coding series. It explains that "Claude Code" here means the command line interface (CLI), also called Claude Code CLI or Terminal CLI. It then shows how to choose the right install guide for your part of the company and how to start Claude Code safely for the first time, from a project-specific folder. The unit assumes you finished the Demo Org Configuration for Vibe Coding badge and that you have little software development experience. It takes about 5 minutes.

---
---

[↩️ Back to **Claude Code for Building Agentforce Agents**](../README.md) · [↪️ Next **2️⃣ Configure Claude Code for Salesforce Development**](../02-configure-claude-code-for-salesforce-development/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [💻 Code Examples](#-code-examples)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. Learning objectives

- Understand what Claude Code is.
- Install Claude Code, based on which part of the organization you work in.
- Run Claude Code for the first time.

### 2. What Claude Code CLI is

- The name 'Claude Code' can refer to a desktop app, a web app and other instances. In this unit it means the Command Line Interface (CLI), called Claude Code CLI or Terminal CLI.
- Claude Code is a terminal-based AI coding assistant. It helps developers write, edit and test code through conversational interaction.
- It has built-in tools for file operations, search, execution and web access. It can read and edit files, run commands on your PC, search codebases and fetch web content.
- You can extend it in several ways. One example is skills, which add reusable knowledge and invocable workflows.
- The CLI gives direct access to the Claude API from your terminal on a Mac or from PowerShell on a Windows PC.
- In short, Claude Code CLI is a text-based interface to the Claude AI that can help you build solutions.
- The badge assumes you completed the Demo Org Configuration for Vibe Coding badge and are new to Claude Code.

### 3. Installing Claude Code

- The install steps are in the announcement from Miguel Milano, 'UNLIMITED Claude Code is now available'. The instructions differ by role and part of the company.
- SEs: use the canvas 'Installing Claude Code for Solutions & Distribution Teams', part of the FY27 Solutions AI Tooling Hub.
- FDEs: use the canvas 'Claude Code for FDEs'.
- T&P: use the canvas 'T&P Claude Code Getting Started Guide'.
- Non-T&P (for example CSG and Marketing): use the canvas 'Installing Claude Code (For Non-T&P)'.

### 4. Running Claude Code for the first time

- Claude Code can create and potentially modify files on your local machine. Always run it from a folder that is specific to your project.
- On Windows, open the Start menu and run PowerShell. On a Mac, press Command (⌘) + Space to open Spotlight Search, type Terminal and press Enter.
- On Windows, go to your user profile with `cd \users\yourusername`. On a Mac, user folders are in /Users/, so use `cd /Users/yourusername`.
- On both systems, make a projects folder with `mkdir claude-projects` and move into it with `cd claude-projects`.
- Make a folder for the current project with `mkdir pronto-demo-org` and move into it with `cd pronto-demo-org`.
- Start Claude with `claude`.
- The next time you run Claude Code, use the `/resume` command inside Claude Code to pick up a previous conversation.

### 5. Resources

- Claude API Documents: Intro to Claude.
- Developer Site: Salesforce CLI Setup Guide: Quick Start.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Claude Code CLI | The terminal-based, text interface to Claude AI that helps you write, edit and test code. Also called Terminal CLI. |
| CLI | Command Line Interface, a text-based tool that you run in a terminal on a Mac or in PowerShell on Windows. |
| Skills | An extension mechanism for Claude Code that adds reusable knowledge and invocable workflows. |
| `/resume` | A command used inside Claude Code to continue a previous conversation. |
| `mkdir` | The command that makes a new folder. |
| `cd` | The command that changes the current directory. |
| PowerShell | The Windows terminal used to run Claude Code CLI. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### First run on Mac or Windows

```bash
# Mac: cd /Users/yourusername
# Windows: cd \users\yourusername
mkdir claude-projects
cd claude-projects
mkdir pronto-demo-org
cd pronto-demo-org
claude
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain that 'Claude Code' in this unit means the CLI (Terminal CLI).
- [ ] Describe Claude Code as a terminal AI coding assistant with file, search, execution and web tools.
- [ ] Name the four install guides by role (SE, FDE, T&P, Non-T&P).
- [ ] Open PowerShell (Windows) or Terminal (Mac).
- [ ] Create and change into `claude-projects` and `pronto-demo-org`.
- [ ] Start Claude with `claude` and resume a conversation with `/resume`.
- [ ] State why you run Claude Code from a project-specific folder.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the Claude Code CLI?

- [ ] A. A specialized Salesforce CLI plugin used for metadata deployment.
- [ ] B. A graphical user interface (GUI) for the Anthropic API.
- [x] **C. A text-based interface to the Claude AI.** ✅
- [ ] D. A dedicated code editor for Vibe Coding Agentforce Agents.

**Answer:** C

> [!TIP]
>
> **Why:** Claude Code CLI is a text-based, terminal interface to the Claude AI that helps you build solutions. It is not a Salesforce CLI plugin, a GUI or a code editor.

### Question 2

Why should you always run Claude Code from a folder that’s specific to your project?

- [ ] A. It helps beginners get familiar with the interface.
- [x] **B. It’s safer that way, because Claude Code can create and potentially modify files on your local machine.** ✅
- [ ] C. It allows you to harness the power of Claude Code in a focused way.
- [ ] D. Doing it that way helps organize your projects.

**Answer:** B

> [!TIP]
>
> **Why:** The unit gives safety as the reason: Claude Code can create and potentially modify files on your local machine, so you limit it to a project folder. The other options may sound reasonable, but they aren't the stated reason.

### Question 3

Which command starts Claude Code once you are in your project folder?

- [x] **A. `claude`** ✅
- [ ] B. `start claude-code`
- [ ] C. `/resume`
- [ ] D. `mkdir claude`

**Answer:** A

> [!TIP]
>
> **Why:** You start Claude Code by typing `claude`. `/resume` is used inside Claude Code, and `mkdir` makes folders.

### Question 4

How do you pick up a previous conversation the next time you run Claude Code?

- [ ] A. Run `cd claude-projects`
- [x] **B. Use the `/resume` command inside Claude Code** ✅
- [ ] C. Reinstall the CLI
- [ ] D. Run `mkdir resume`

**Answer:** B

> [!TIP]
>
> **Why:** The `/resume` command within Claude Code returns you to an earlier conversation.

### Question 5

Which tools does Claude Code have built in?

- [x] **A. File operations** ✅
- [x] **B. Search** ✅
- [x] **C. Execution** ✅
- [x] **D. Web access** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The unit lists built-in tools for file operations, search, execution and web access. Together they let it read and edit files, run commands, search codebases and fetch web content.

### Question 6

How do you open a terminal on a Mac?

- [ ] A. Open the Start menu and run PowerShell
- [x] **B. Press Command (⌘) + Space, type Terminal and press Enter** ✅
- [ ] C. Run `claude` from the Dock
- [ ] D. Open Salesforce Setup

**Answer:** B

> [!TIP]
>
> **Why:** On a Mac you use Spotlight Search (Command + Space) and open Terminal. PowerShell is for Windows.

### Question 7

Which install guide should a Solutions Engineer (SE) follow?

- [x] **A. Installing Claude Code for Solutions & Distribution Teams (FY27 Solutions AI Tooling Hub)** ✅
- [ ] B. Claude Code for FDEs
- [ ] C. T&P Claude Code Getting Started Guide
- [ ] D. Installing Claude Code (For Non-T&P)

**Answer:** A

> [!TIP]
>
> **Why:** SEs use the canvas 'Installing Claude Code for Solutions & Distribution Teams'. The others are for FDEs, T&P and non-T&P roles.

### Question 8

Which statements about extending Claude Code are true?

- [x] **A. Skills add reusable knowledge and invocable workflows.** ✅
- [ ] B. Claude Code cannot be extended.
- [x] **C. Claude Code can run commands on your PC.** ✅
- [ ] D. Claude Code only works with the desktop app.

**Answer:** A, C

> [!TIP]
>
> **Why:** Skills are an extension mechanism, and Claude Code can run commands on your PC. It can be extended, and in this unit the CLI is the focus, not only the desktop app.

### Question 9

In the example in this unit, what is the project-specific folder name?

- [ ] A. `claude-projects`
- [x] **B. `pronto-demo-org`** ✅
- [ ] C. `yourusername`
- [ ] D. `Users`

**Answer:** B

> [!TIP]
>
> **Why:** `claude-projects` is the general projects folder. `pronto-demo-org` is created inside it for the current project.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | A, B, C, D |
| 6 | B |
| 7 | A |
| 8 | A, C |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Install and Run Claude Code for the First Time](https://trailhead.salesforce.com/content/employee/modules/claude-code-for-building-agentforce-agents/install-and-run-claude-code-for-the-first-time)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Claude Code for Building Agentforce Agents**](../README.md) · [↪️ Next **2️⃣ Configure Claude Code for Salesforce Development**](../02-configure-claude-code-for-salesforce-development/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
