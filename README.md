# Spot the Faulty Batch — Data Pack

**GAIN ERG × ETPS · AI Bridges Workshop · 3 Dec 2026**

## Mission (40 min challenge + 10 min scoring & pitches)
Our SSD factory has about **1 in 15 faulty SSD batches**. An AI tool checked 150 past SSD batches and wrote a short report (**Page 2 of the Team Brief**) claiming:

> *"98% accurate — switch it on today!"*

Fact-check the report with real data, pick up to **6 likely-faulty new batches** to inspect, and tell your boss: **switch it on today, or not yet?**

## Files (upload or copy-paste straight into ChatGPT or Gemini)
- `past_batches.csv` — 150 past SSD batches, 9 sensors, status (`ok` / `faulty`)
- `new_batches.csv` — 30 new SSD batches (`N01`–`N30`), status hidden

## Columns
| Column | Meaning |
|---|---|
| `batch_id` | Batch ID (`B001`–`B150` past; `N01`–`N30` new) |
| `timestamp` | When checked |
| `sensor_xxx` | 9 unnamed factory machine sensors (blank = missing reading) |
| `status` | `ok` or `faulty` (`past_batches.csv` only) |

## The 6-Batch Limit
Pick **at most 6 likely-faulty batches** from `new_batches.csv` to inspect:
- Good batch inspected = **2 hours wasted**.
- Faulty batch missed = **reaches a customer**.

## Timing
- **Start (3 min):** Brief & choose your 5 roles (see your Role Sheet).
- **Team work (37 min):** Work at your own pace. Product Owner submits the **Team Answer Form ONCE** before the countdown hits 0.
- **Scoring & pitches (10 min):** Top 3 teams pitch on stage (60 seconds each) → Winners!

## Source
Real semiconductor line data: **SECOM dataset**, McCann & Johnston (2008), UCI Machine Learning Repository (CC BY 4.0). 9 of 590 sensors, 180 of 1,567 batches. Public dataset (safe to upload today). Not Micron data.
