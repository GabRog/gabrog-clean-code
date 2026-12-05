1. Use self-explanatory code, not the comments.
2. Code should be human-readable, comments aren't needed. It should be possible to read the code like a prose. 
3. Never use comments for visual separation of logical code blocks - extract code blocks into functions instead
4. Only valid reason for comment: 
	- referencing a bug or issue (`// BUG-123: reason`)
	- `TODO`
	- `FIXME`