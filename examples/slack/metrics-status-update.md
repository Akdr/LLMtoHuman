*PR and DORA update* :tada:

• The PR and DORA recompute went well: all weeks from Jan 2025 are now computed on the new path, and both are live on dev since 17:52 (deploy 4c9a2e17).
• We checked the numbers: PR flow matches the old values, and D2 lead time now matches the API in every week. D1 is higher in some weeks, which is correct: the old path counted 0 for repos it didn't observe in its run.
• The old runs go away: the old night DORA path is already gone, and the old 4-hour PR flow step in the nightly PR run is next.
• With this, the main work for this source is done, so both Jira and GitHub are live. One step closer to closing copperfield, and not far at all.
• Plan: we let it run for this week, do some chart updates, and then decide together whether we feel ready to close it.
The 19:00 Flow run runs as normal tonight, since the recompute finished early.
*Sent using* @Claude
