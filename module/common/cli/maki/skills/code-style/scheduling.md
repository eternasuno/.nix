# Scheduling

Assume a single process instance for recurring scheduled work and durable background jobs.

- Store the next due instant as runtime state on save. Check `due <= now` without matching wall-clock text or deriving due work from the last run.
- Use the stored schedule as the queue. Skip in-memory queues and dedupe sets. Claim one due item by inserting a `running` attempt. Make check-and-insert atomic with a unique constraint, such as a partial unique index on the job ID for `running` attempts. Manual runs use the same claim.
- Finish only the matching attempt ID in `running` status. In that transaction, advance the next due time from a fresh clock read, never the previous due time. Update any runtime aggregates (last success, consecutive failures, last error) there too.
- Only with a single instance, mark leftover `running` attempts interrupted at startup. Exclude them from failure counts.
- Database failures while claiming or finishing follow SKILL.md (Correctness and failures). Log the app's own database failure before exiting.
