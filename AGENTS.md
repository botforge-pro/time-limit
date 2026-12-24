# time-limit

Before the first action, open the development wiki through MCP and follow its reading procedure:
wikilayer://wikilayer.org/smee-again/codestyle
Read all common rules, scan the entire task outline, and read every section that could affect the work. Before the first edit, record what you read and why you skipped any top-level task branch.
Never rely on memory to save time. Before each new phase of work, open the wiki and reread each applicable section in full. If you're unsure whether a section applies, read it.

The process tests start this CLI and helper processes. Run them through Make;
`TIME_LIMIT` names an already checked supervisor used to bound the complete test
recipe. The binary being tested is built separately into `bin/time-limit`.
