# Searching

1. **jcodemunch first.** In an indexed repo, use the jcodemunch MCP tools for code search and navigation:
   - `route`: describe the task in plain words ("who calls X", "what breaks if I change Y") and it picks the action.
   - `menu`: search the catalog of actions.
   - `order`: run an action, such as `search_symbols`, `search_text`, `find_references`, `get_file_tree`, or `get_ranked_context` for "how does X work".

   Index the repo with jcodemunch when it isn't indexed yet, and reindex after large changes.
2. **`rg` (ripgrep) as the fallback.** Use it when jcodemunch comes up empty or doesn't fit: non-code files, a repo that isn't indexed, or output from other commands.
   - Use `rg` over `grep`, `find`, `ag`, `ack` and the built-in search tools.
   - `cmd | rg pattern` replaces `cmd | grep pattern`.
   - `rg -n -i -B2 -A8 pattern` replaces `grep -n -i -B2 -A8 pattern`.
   - For file names, use `rg --files | rg name`.
3. **Never use `grep`, not even as a pipe filter** (`cmd | grep x`).
