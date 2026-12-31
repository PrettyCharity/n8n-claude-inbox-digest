# Workflows

`inbox-digest.json` is the inbox digest workflow. Setup steps are in the [main README](../README.md).

After changing it in n8n, export it (Workflow menu → Download) and replace the file.

Before committing an export, check it for:
- credential names or IDs you do not want public
- webhook URLs and instance hostnames
- your own addresses in the **Config** node
- real email addresses or message content in pinned test data
