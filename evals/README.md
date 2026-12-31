# Evals

Measure the digest against `sample-data/emails.json`, which has `expected_priority` and `expected_category` labels.

| Run date | Model | Emails | Priority accuracy | Category accuracy | Urgent precision | Notes |
|---|---|---|---|---|---|---|
| 2026-12-31 | claude-opus-5-5 | 5 | 0.80 | 1.00 | 0.67 | First live run, $0.014. The team meeting on "donderdag" was flagged urgent, because the run itself was on a Thursday. The sample run has used a fixed date since then. |

To fill in a row, run the workflow from **Test with sample emails** and copy the values from the **Score sample run** node.

The set has 30 synthetic emails in English, German, French and Dutch: 11 urgent, 8 normal and 11 low. Some are there to catch typical mistakes:

- marketing that claims to be urgent (e22)
- an instruction to the AI hidden in an email (e27)
- a forward where the real message is in the quoted part (e28)
- a solved problem with the old urgent text still quoted below (e29)
- "tomorrow" in an email from yesterday (e30)

If you add emails, add them to `sample-data/emails.json` and to the **Sample emails** node.
