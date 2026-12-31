# Privacy and safety checklist

- Derive the owner from the authenticated session and enforce it on each record, private object and download. Test with two synthetic accounts.
- Encrypt data in transit and at rest. Use server-side secrets. Keep documents, model prompts containing personal information and credentials out of logs and Git.
- Check file size, type and parseability before persistence or model use. Limit decompressed data, processing time and memory. Reject unsupported formats with a recovery message.
- Parse supported LaTeX fields as text only. Escape candidate input and allow only approved link schemes. Compile trusted templates in an isolated temporary directory with no network or shell execution.
- Require consent before external AI processing. Remove contact details locally, including those inside free text. If redaction is uncertain, pause for review.
- Before a real pilot, document retention periods, provider handling and deletion of originals, derived files and backups. Verify deletion using synthetic records.
