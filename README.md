<div align="center">

# ⏳ Countdown Timer (`Countdown_timer`)

**Lightweight Python 3 terminal countdown CLI with multi-unit duration parsing and live in-place `dd:hh:mm:ss` rendering.**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Dependencies](https://img.shields.io/badge/Dependencies-Standard_Library_Only-10B981?style=flat-square)](countdowntimer.py)
[![License](https://img.shields.io/badge/License-Proprietary-DC2626?style=flat-square)](LICENSE.md)
[![Technical Report](https://img.shields.io/badge/Technical_Report-PDF-6366F1?style=flat-square)](REPORT.pdf)

</div>

---

## 🖼️ Visual Preview & Architecture

```mermaid
flowchart LR
    A["CLI Input<br/>(Days, Hours, Minutes, Seconds)"] --> B{"Integer Validation<br/>(try / except ValueError)"}
    B -- Valid --> C["get_total_seconds()<br/>Normalize to Total Seconds"]
    B -- Invalid --> D["Validation Message<br/>Please enter valid integers"]
    C --> E["countdown_timer()<br/>1-Second Loop via time.sleep(1)"]
    E -- "total_seconds > 0" --> F["In-Place Terminal Display<br/>00d:00h:00m:00s (\\r)"]
    F --> E
    E -- "total_seconds == 0" --> G["Completion Notice<br/>Time's up!"]
```

**Terminal Display Format:**

```text
00d:01h:25m:40s  (live single-line carriage-return updates) -> Time's up!
```

---

## Existing Solutions & Critical Gaps

- **Single-Unit Timer Scripts**: Many basic CLI timers accept only raw seconds or minutes, forcing users to manually convert multi-day or multi-hour durations.
- **Noisy Multi-Line Terminal Output**: Naive implementations print a new line on every tick, flooding the terminal scrollback buffer during long countdowns.
- **External Dependency Overhead**: Feature-heavy timer packages often require third-party terminal UI libraries or virtual environments for simple countdowns.
- **Unhandled Input Errors**: Minimal scripts frequently crash with unhandled `ValueError` tracebacks when non-integer values are entered at the prompt.

---

## Proposed Solution

`Countdown_timer` provides a self-contained, 29-line Python 3 CLI (`countdowntimer.py`) that relies exclusively on the Python Standard Library (`time`). It prompts for days, hours, minutes, and seconds, normalizes them into total seconds via `get_total_seconds()`, validates all inputs inside a `try ... except ValueError` block, and renders a live, zero-padded `00d:00h:00m:00s` countdown in place using carriage-return (`\r`) output.

---

## Technical Approach & System Architecture

The application follows a linear input-validation-loop pipeline in `countdowntimer.py`:

```mermaid
flowchart TD
    A["CLI Prompts (days, hours, minutes, seconds)"] --> B{"Integer Parsing (try / except ValueError)"}
    B -- "Invalid Input" --> C["Print Error: Please enter valid integers for time."]
    B -- "Valid Integers" --> D["get_total_seconds(days, hours, minutes, seconds)"]
    D --> E["countdown_timer(total_seconds)"]
    E --> F{"total_seconds > 0"}
    F -- "Yes" --> G["Decompose via // and % into dd:hh:mm:ss"]
    G --> H["print(timer, end='\r') and time.sleep(1)"]
    H --> I["Decrement total_seconds -= 1"]
    I --> F
    F -- "No" --> J["Print Completion: Time's up!"]
```

---

## Impact

- **Zero-Dependency Portability**: Runs on any standard Python 3 environment without installing third-party packages.
- **Clean Terminal UX**: Keeps the terminal uncluttered during long-running countdowns by overwriting a single line in place.
- **Predictable Error Handling**: Prevents stack-trace crashes on malformed user input while keeping the codebase concise and easy to audit.

---

## ✨ Key Features

- **Multi-Unit Duration Input**: Accepts separate integer prompts for days, hours, minutes, and seconds in `countdowntimer.py` and aggregates them into total seconds via `get_total_seconds()`.
- **Live In-Place Terminal Rendering**: Formats remaining time as zero-padded `00d:00h:00m:00s` and overwrites the active terminal line using carriage-return (`\r`) output.
- **Deterministic 1-Second Tick Loop**: Decomposes remaining seconds into days, hours, minutes, and seconds using integer floor division (`//`) and modulo (`%`) with `time.sleep(1)` intervals.
- **Graceful Input Validation**: Guards CLI prompts with a `try ... except ValueError` block to handle non-integer input cleanly without crashing.
- **Zero External Dependencies**: Implemented concisely in 29 lines using only Python 3's built-in `time` module.

---

## 🛠️ Tech Stack

| Layer | Technology | Role in Repository |
| :--- | :--- | :--- |
| **Language** | Python 3 (`countdowntimer.py`) | Core CLI application logic and duration conversion |
| **Timing & Scheduling** | Python Standard Library (`time`) | 1-second blocking tick intervals via `time.sleep(1)` |
| **User Interface** | Standard I/O (`input()` & `print(..., end='\r')`) | Interactive prompt ingestion and single-line terminal refresh |
| **Documentation** | Markdown, Mermaid & PDF (`REPORT.pdf`) | System workflow diagramming and technical documentation |
| **Licensing** | Proprietary Notice (`LICENSE.md`) | Intellectual property and usage governance |

---

## 👤 Author & Links

<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>

---

## 🔒 License

Copyright © 2024–2026 **Tharunkumar K**. All Rights Reserved.  
This repository is governed by a Proprietary and Strictly Restricted Software License. See [LICENSE.md](LICENSE.md) for full terms and [REPORT.pdf](REPORT.pdf) for the accompanying technical report.

<!--
SEO & Recruiter Metadata:
Project: Countdown_timer (Python Terminal Countdown CLI)
Author: Tharunkumar K | B.Tech IT, V.S.B. Engineering College (VSBEC), Karur
Stack: Python 3, Python Standard Library (time), CLI / Terminal I/O, Mermaid Architecture
Capabilities: Multi-unit duration conversion (days, hours, minutes, seconds), real-time carriage-return terminal countdown display (00d:00h:00m:00s), ValueError input validation, zero third-party dependencies.
Repository: https://github.com/Tharun4743/Countdown_timer
-->