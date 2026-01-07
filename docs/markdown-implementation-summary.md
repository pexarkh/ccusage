--markdown (short: -M) flag to output usage reports as markdown tables.

# Files Modified

1. `apps/ccusage/src/_shared-args.ts`

- Added markdown flag to shared CLI arguments

2. `packages/terminal/src/table.ts`

- Added createMarkdownTable() - Creates markdown table from headers/rows
- Added formatMarkdownUsageRows() - Formats usage data for markdown
- Added formatMarkdownTotalsRow() - Formats totals with bold styling
- Added getMarkdownUsageHeaders() - Gets standard header config
- Added supporting types: MarkdownTableConfig, MarkdownUsageRow, MarkdownModelBreakdown

3. Command files updated:

- daily.ts - Markdown output with breakdown support
- monthly.ts - Markdown output with breakdown support
- session.ts - Markdown output with Last Activity column
- blocks.ts - Custom markdown format with REMAINING/PROJECTED rows

# Usage Examples

```bash
npx ccusage daily --markdown      # Daily report as markdown
npx ccusage monthly -M            # Monthly report (short flag)

# from the project directory
pnpm build
node apps/ccusage/dist/index.js --markdown > ccusage.md
```
