# Obsidian Syntax & System Reference for Agents

## 1. Advanced Formatting Syntax
- **Tables:** Use `|` for columns and `-` for headers. Align with `:` (e.g., `:-:` for center). Use `\|` to escape pipes inside cells.
- **MathJax:** Use `$$` for blocks and `$` for inline LaTeX (e.g., `$e^{i\pi} + 1 = 0$`).
- **Mermaid Diagrams:** Use ```mermaid code blocks. Add `class NodeName internal-link` to make nodes clickable.

## 2. Core Editing & Formatting (Obsidian Help)
- **Basic Formatting:** `**Bold**`, `*Italic*`, `~~Strikethrough~~`, `==Highlight==`.
- **Obsidian Flavored Markdown (OFM):** - **Callouts:** `> [!INFO]` (Types: note, abstract, info, todo, tip, success, question, warning, failure, danger, bug, example, quote).
    - **Links:** `[[Note Name|Alias]]` for internal; `[Text](URL)` for external.
- **Tags:** Use `#tag-name`. Valid characters: letters, numbers, forward slash (for hierarchy). No spaces.
- **Properties (YAML):** Use `---` at the top of the file to define metadata (e.g., `tags:`, `aliases:`, `date:`).
- **Attachments:** Embed images/files using `![[file.png]]`. Resize with `![[file.png|100]]`.
- **Folding:** Use `# Headers` or indented lists to create collapsible sections.
- **HTML Content:** Obsidian supports basic HTML (e.g., `<kbd>Ctrl</kbd>`, `<u>Underline</u>`, `<br>`).
- **Embeds:** `![[Note Name#Section]]` or `![[Note Name#^blockid]]` to transclude content.

## 3. Tasks Plugin Syntax
- **Task Creation:** Use `- [ ] Task Description`.
- **Dates & Scheduling:**
    - **Due Date:** `📅 YYYY-MM-DD`
    - **Scheduled Date:** `⏳ YYYY-MM-DD`
    - **Start Date:** `🛫 YYYY-MM-DD`
    - **Created Date:** `➕ YYYY-MM-DD`
    - **Done Date:** `✅ YYYY-MM-DD`
- **Recurrence:** `🔁 every [day|week|month|year]` (e.g., `🔁 every weekday`).
- **Priority:** `⏫` (High), `🔼` (Medium), `🔽` (Low).
- **Natural Language:** The plugin supports auto-parsing dates like "today", "tomorrow", or "every Tuesday" when using the Task modal.

## 4. Organizational Structure
- **Aliases:** Add `aliases: [Alternative Name]` to YAML to link to one note by multiple names.
- **Multiple Cursors:** `Alt + Click` to place multiple cursors; `Ctrl + Alt + Up/Down` to stack.
- **Search & Views:** - `line:(word1 word2)` for line-based search.
    - `path:"Folder Name"` to scope search.
    - `tag:#work` to filter by tag.

## 5. Embed Web Pages
- Use `<iframe>` for external sites:
  `<iframe src="https://example.com" width="100%" height="400"></iframe>`
