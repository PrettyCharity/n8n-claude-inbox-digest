# n8n + Claude Inbox Digest

Daily AI digest of a busy inbox: n8n collects new emails from Gmail, Claude classifies and summarises them, and you get one prioritised digest by email.

Scenario **S0** of a Claude + n8n learning plan focused on EU SME automation.

## Business problem

Knowledge workers in SMEs lose 1–2 hours a day triaging email. A short, prioritised digest each morning cuts that time and surfaces urgent items (customer complaints, invoices, deadlines) early.

| Metric | How it is measured |
|---|---|
| Minutes saved per day | Triage time before vs. after, self-reported for 2 weeks |
| Precision on "urgent" | Share of emails flagged urgent that really were (see `evals/`) |
| Cost per digest | Token cost is printed at the bottom of each digest; add hosting |

## How it works

![The workflow in n8n](docs/workflow.png)

```mermaid
flowchart LR
    A[Schedule<br/>07:30 daily] --> B[Gmail<br/>emails since last digest]
    T[Manual test] --> S[Sample emails]
    B --> C[Clean<br/>drop signatures and quotes]
    S --> C
    C --> D[Claude<br/>classify + summarise]
    D --> E[Build digest]
    E --> F[Email to you]
    E --> G[Score against labels<br/>test run only]
```

- **No gaps:** each run starts where the last delivered digest ended. If a run fails, the next one covers the same emails, up to 7 days back.
- **Nothing hidden:** an email that Claude skips is listed as "Not classified".
- **Fixed output format:** Claude must answer in the JSON schema from `prompts/output-schema.json`. The workflow calls the API with an HTTP Request node, because the Anthropic node in n8n 3.4.4 has no setting for this.

## Repository layout

| Path | Contents |
|---|---|
| `workflows/inbox-digest.json` | The workflow, ready to import |
| `prompts/` | Claude system prompt and output schema |
| `sample-data/` | Synthetic emails for testing (no real data) |
| `evals/` | Accuracy results |
| `docs/` | Screenshot |

## Setup

You need n8n (built and tested on 3.4.4), an [Anthropic API key](https://platform.claude.com/), and a Gmail account.

### 1. Import and test with sample emails

1. In n8n, create a workflow, open the **...** menu, choose **Import from file** and select `workflows/inbox-digest.json`.
2. Open **Claude: classify and summarise** and create an **Anthropic** credential with your API key.
3. Run the workflow from **Test with sample emails**. It sends no email.
4. Open **Score sample run** to see the accuracy, the cost and the digest HTML. The test always runs as if it were 15 December 2026, so results are comparable between days.

### 2. Connect your inbox

Choose one way to register the app with Google. An app can't be switched later from one to the other.

| | External app in Testing | Personal mode |
|---|---|---|
| Sign-in lasts | 7 days, then sign in again in n8n | No 7-day limit |
| Who can sign in | Test users you add | Only the Google account that creates the app |
| Tested with this workflow | Yes | Not yet |

**External app in Testing**

1. In the [Google Cloud Console](https://console.cloud.google.com/), create a project and enable the [Gmail API](https://console.cloud.google.com/apis/library/gmail.googleapis.com).
2. Set up the OAuth consent screen with user type **External**. Under **Audience > Test users**, add the Gmail address you want to read. You don't need to publish the app: publishing requires public [home page, privacy policy and terms links](https://support.google.com/cloud/answer/15549049).
3. Under **Clients**, create an OAuth client of type **Web application**. As redirect URI, use the one that n8n shows in the credential, usually `http://localhost:5678/rest/oauth2-credential/callback`.

**Personal mode**

1. Sign in to Google with the Gmail account you want to read and open the [Personal mode page](https://console.cloud.google.com/auth/overview/personal). It creates the project and the client in one step. See [Google's description](https://support.google.com/cloud/answer/15544987).
2. Choose **Web application**, with the same redirect URI as above. Copy the client secret before you close the window.
3. Check that the [Gmail API](https://console.cloud.google.com/apis/library/gmail.googleapis.com) is enabled in the new project.

**Then, in n8n**

1. In **Get new emails**, create a **Gmail OAuth2** credential with the client ID and secret.
2. Turn on **Custom Scopes** and replace the content of **Enabled Scopes** with `https://www.googleapis.com/auth/gmail.readonly`. The workflow only reads email. By default, n8n also asks for the right to send and permanently delete it.
3. Sign in with Google. For an app in Testing, Google warns that it isn't verified. That is expected for your own app.

More detail: [n8n guide to Google credentials](https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service).

### 3. Send the digest

1. In **Send digest by email**, select an **SMTP** credential. For Gmail, use host `smtp.gmail.com`, port 465, SSL on, and an [app password](https://support.google.com/accounts/answer/185833), not your normal password. The user is the Gmail address the app password belongs to. Leave **Client Host Name** empty.
2. In **Config**, set `digestTo` and `digestFrom`.
3. Run the workflow from **Every day at 07:30** and check your inbox.
4. **Publish** the workflow. It now runs every day at 07:30, Amsterdam time. n8n must be running at that time.

## Settings

All settings are in the **Config** node.

| Setting | Default | Meaning |
|---|---|---|
| `model` | `claude-opus-5-5` | `claude-haiku-5-5` costs about 38 times less, but missed 1 and 2 of 11 urgent emails in our two test runs. See [`evals/`](evals/README.md). |
| `maxEmails` | 50 | Newest emails per digest. The digest says so when it reaches the limit. |
| `maxBodyChars` | 2000 | Text sent to Claude per email |
| `lookbackHours` | 24 | Period covered by the first digest |
| `maxCatchUpDays` | 7 | How far back to go after failed runs |
| `systemPrompt` | see `prompts/system-prompt.md` | Keep the file and this setting the same |

The prices for the cost line are in the **Build digest** node. The time and time zone are in the **Every day at 07:30** node and the workflow settings. The digest covers the Gmail inbox only, without archived mail or mail you sent yourself. Attachments are not read.

## Pause or remove

**To pause:** click **Unpublish** on the workflow in n8n. Nothing runs or costs money after that, and you can publish it again at any time.

**To remove everything,** follow this order:

1. **Workflow:** unpublish it in n8n.
2. **Stored emails:** delete the workflow's entries under **Executions**. They contain the text of real emails.
3. **Google access:** remove the app from your [Google account connections](https://myaccount.google.com/connections). n8n can then no longer read the inbox.
4. **Google project:** select the project you created for the digest in [Cloud Console settings](https://console.cloud.google.com/iam-admin/settings) and click **Shut down**. This also removes the client ID and secret. Check the project name first.
5. **App password:** delete it on the [App passwords page](https://myaccount.google.com/apppasswords), unless something else uses it, such as n8n's own password reset emails.
6. **n8n:** delete the workflow, then its Gmail and SMTP credentials.
7. **Anthropic:** delete the credential and its [API key](https://platform.claude.com/settings/keys), unless something else uses them, such as the n8n Assistant.
8. **Local copies:** delete any downloaded `client_secret….json` file.
9. **Digests:** delete the digest emails from your inbox if you don't want to keep them.

With read-only Gmail access, there is nothing to undo in your existing email.

## Data protection (GDPR)

- Emails contain personal data. Use synthetic data while developing.
- Self-host n8n in an EU region. The workflow sends Claude the sender, subject and cleaned text of each email, and no attachments.
- n8n stores the emails in its execution history. Shorten or switch off saved executions in the workflow settings before using a real business inbox.
- Check your Anthropic data processing terms (DPA) before production use.

## Status

- [x] Workflow built and exported
- [x] First run with the live Claude API on sample emails
- [x] First run with a real Gmail inbox
- [x] Prompt tuned on sample data
- [x] Eval: urgent-flag precision measured on sample data
- [ ] One-week trial on a real inbox
- [ ] Demo GIF in `docs/`

## Licence

MIT, see [LICENSE](LICENSE).
