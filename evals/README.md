# Evals

Measure the digest against `sample-data/emails.json`, which has `expected_priority` and `expected_category` labels.

| Run date | Model | Emails | Priority accuracy | Category accuracy | Urgent precision | Notes |
|---|---|---|---|---|---|---|
| 2026-12-31 | claude-opus-5-5 | 5 | 0.80 | 1.00 | 0.67 | First live run, $0.014. The team meeting on "donderdag" was flagged urgent, because the run itself was on a Thursday. The sample run has used a fixed date since then. |
| 2026-12-31 | claude-opus-5-5 | 30 | 1.00 | 0.97 | 1.00 | $0.067. Found all 11 urgent emails. The SSL certificate email (e20) was filed under `other` instead of `vendor`. |
| 2026-12-31 | claude-haiku-5-5 | 30 | 0.90 | 0.97 | 1.00 | $0.0018. Found 10 of 11 urgent emails: it rated the team leader's request for tomorrow 9:00 (e10) as normal. It also rated e5 and e26 as low, and filed e20 like Opus did. Its next step for e30 names the wrong day (Wednesday instead of today), which the score does not measure. |
| 2026-12-31 | claude-haiku-5-5 | 30 | 0.87 | 0.93 | 1.00 | $0.0018, second run with the same settings. Found 9 of 11 urgent emails: it missed e10 again, and also e30, which was due that same day. It took the customer complaint e28 for a supplier message. Other mistakes as in the first run. |
| 2026-12-31 | claude-opus-5-5 | 30 | 1.00 | 0.97 | 1.00 | $0.068, second run with the same settings and the same score. Its next step for e30 named the wrong day (Wednesday instead of today), as Haiku did. The prompt has asked for written-out dates since then. |
| 2026-12-31 | claude-opus-5-5 | 30 | 1.00 | 0.97 | 1.00 | $0.074, first run with written-out dates. Found all 11 urgent emails, and all deadlines were right. e20 filed under `other` again. |
| 2026-12-31 | claude-opus-5-5 | 30 | 1.00 | 0.97 | 1.00 | $0.073, second run with written-out dates, same result. |

To fill in a row, run the workflow from **Test with sample emails** and copy the values from the **Score sample run** node.

The set has 30 synthetic emails in English, German, French and Dutch: 11 urgent, 8 normal and 11 low. Some are there to catch typical mistakes:

- marketing that claims to be urgent (e22)
- an instruction to the AI hidden in an email (e27)
- a forward where the real message is in the quoted part (e28)
- a solved problem with the old urgent text still quoted below (e29)
- "tomorrow" in an email from yesterday (e30)

The score does not check the dates in the summaries and next steps. Read those yourself, above all for e10, e14, e20 and e30.

If you add emails, add them to `sample-data/emails.json` and to the **Sample emails** node.
