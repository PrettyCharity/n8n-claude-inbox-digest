# Evals

Measure the digest against `sample-data/emails.json`, which has `expected_priority` and `expected_category` labels.

| Run date | Model | Emails | Priority accuracy | Category accuracy | Urgent precision | Notes |
|---|---|---|---|---|---|---|
| 2026-12-31 | claude-opus-5-5 | 5 | 0.80 | 1.00 | 0.67 | First live run, $0.014. The team meeting on "donderdag" was flagged urgent, because the run itself was on a Thursday. The sample run has used a fixed date since then. |

To fill in a row, run the workflow from **Test with sample emails** and copy the values from the **Score sample run** node.

Add more labelled synthetic emails (aim for 30+) before trusting the numbers. Add them to `sample-data/emails.json` and to the **Sample emails** node.
