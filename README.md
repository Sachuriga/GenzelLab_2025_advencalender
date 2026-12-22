# Genzel Lab advent calendar 2025

A Streamlit app that randomly assigns lab members to the advent calendar bags.

## Install and run

```bash
pip install -r requirements.txt
streamlit run app.py
```

Click **Generate / Shuffle** in the sidebar. Every click makes a new random allocation.

## How it works

- There is one bag for each day from 1 to 24, plus a second bag on day 8.
- With fewer people than bags, some people get more than one. With more people, bags are shared.
- Day 24 is assigned to a fixed name.
- The new intern is never assigned to day 1.
- Weekend bags are picked up on a weekday: Saturday's on Friday, Sunday's on Monday.

The result can be downloaded as CSV or as a printable HTML calendar.

## Settings

At the top of `app.py`:

- `CURRENT_YEAR`: used to work out the weekdays
- `FIXED_NAME_24`: the name assigned to day 24
- `NEW_INTERN_NAME`: the name that is kept off day 1
- `DATA_URL`: link to an Excel file with the names in the first column
