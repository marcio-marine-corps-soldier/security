<img width="1344" height="756" alt="soc" src="https://github.com/user-attachments/assets/44ae35f2-70e7-448a-8f35-335d96a51920" />

# SOC Analyst Training Simulator 4.0

A browser-based shift simulator for a Tier 1 (N1) SOC analyst, contained within a single HTML file. All data and actions are entirely fictional.

![Main screen](docs/img/tela.png)

## Features

- Shift durations from 1 to 12 hours, featuring 46 alerts in the queue and 23 emergency calls.
- 30-minute test shift (includes 1 alert and 1 call).
- Real-time (×1) or accelerated (×2, ×5, ×10) clock, with SLA tracking.
- 9 scenario types, mapped to the MITRE ATT&CK framework where applicable.
- Query language for simulated logs.
- Workflow: investigate, classify, mitigate or escalate, and close.
- Operational and Training modes.
- Exportable shift report with competency-based scoring.

![Emergency call](docs/img/chamada.png)

## How to Run

1. Download or clone the repository.
2. Open `SHIFT-SOC-JR-4.html` in your web browser. No installation or external dependencies are required.
3. Click **Log in and start shift** (the login is simulated and pre-filled).

The **Tests** button in the top navigation bar runs internal tests.

## Documentation

[Analyst Manual (PDF)](docs/Manual-do-Analista.pdf)

## Example Query

```
source:iam AND result:failed | stats count by user
```

## Limitations

- Reloading the page will erase the current shift.
- The login process does not perform actual authentication; do not use real passwords.
- There is no integration with SIEM, EDR, or other real-world security tools.
- Response actions do not require approval.
- Duplicate entries are not automatically validated. - The alerts cover 9 types of scenarios, and some of the titles reveal the answer.
- The score measures, in part, quantity (number of inquiries) and completeness—not just quality.
