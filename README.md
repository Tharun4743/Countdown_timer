# Countdown_timer — Terminal Countdown CLI

[![Python](https://img.shields.io/badge/Language-Python_3-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org/)

A lightweight **29-line Python CLI** (`countdowntimer.py`) that accepts a duration in seconds via `input()` and renders a live `dd:hh:mm:ss` countdown in the terminal using `time.sleep(1)`.

---

## ⚙️ Technical Approach & System Architecture

```mermaid
flowchart LR
    Input["User Input (Seconds)"] --> Loop["1-Second Sleep Loop (divmod)"]
    Loop --> Output["Live Terminal Output (dd:hh:mm:ss)"]
```

### ⚡ Usage

```bash
python countdowntimer.py
```

---

## 🔒 License

Governed by [LICENSE.md](LICENSE.md). • [Technical Report](REPORT.pdf)
