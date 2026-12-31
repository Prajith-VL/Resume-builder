# Proposed data model

Every private record has an owner. Derive ownership from the authenticated session. Prevent references between records owned by different accounts.

| Entity | Key data | Invariant |
| --- | --- | --- |
| ProfileRevision | id, owner, approved_at, contact fields | Create a new revision for approved changes |
| Fact | id, profile_revision_id, text, source reference, confirmation status | Planned and unsupported work cannot support a claim |
| JobDescription | id, owner, text | Retain the input used for analysis |
| Requirement | id, job_id, quote, priority | Quote must occur in the job description |
| Match | requirement_id, profile_revision_id, status, fact_ids | A supported match references relevant facts |
| Generation | id, owner, request_id, input fingerprint, status, checkpoint, reserved spend | Unique owner and request_id |
| ResumeRevision | id, generation_id, parent_id, content, approved_at | Edits create a new revision |
| Claim | id, resume_revision_id, text, fact_ids | Recheck support after an edit |
| Export | id, resume_revision_id, private file keys, validation results | Return files only after checks pass |

Store file contents in private storage. Keep identifiers and ownership checks in the database. Decide deletion and backup retention before processing real resumes. A deletion policy must cover derived files too.
