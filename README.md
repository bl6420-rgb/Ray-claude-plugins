# Ray's Claude plugins

Five small, free plugins for Claude. Each does one job.

- **Drawing Set QC** (`drawing-set-qc`): Check a drawing set before you issue it: title blocks, sheet numbers, revisions, the drawing index and cross-references. Upload the PDFs or paste the sheet list and get a punch list of what to fix, sheet by sheet. For drafters, designers and engineers. Made by a drafter with 12+ years of production drafting (Redline CAD Services).
- **Redline Pickup** (`redline-pickup`): Turn a marked-up PDF or photo of redlines into a numbered pickup list a drafter can work through and check off: every markup, where it is, what to change, and what needs a question back to the engineer. Made by a drafter with 12+ years of production drafting (Redline CAD Services).
- **Spanish for Customers** (`spanish-for-customers`): Write to Spanish-speaking customers in natural US Spanish: texts, signs, estimates, appointment reminders, review replies and flyers. Paste your English and get Spanish that reads like a person wrote it, plus the English back so you know what it says. For small businesses in the US.
- **Job Estimate Writer** (`job-estimate-writer`): Write a clear, professional estimate or quote for a trade or home service job from your rough notes: scope, line items, totals worked out for you, what is not included, payment terms and how long the price holds. In English, Spanish or both.
- **CAD Command Coach** (`cad-command-coach`): Fast, exact answers for AutoCAD users: which command to use, the steps and options, the system variable to change, and how to fix the thing that just broke (missing xrefs, wrong scale, text that will not plot, frozen layers, huge file size). Made by a drafter with 12+ years of production drafting (Redline CAD Services). Not affiliated with Autodesk.

Each plugin lives in its own folder under `plugins/`. MIT license.

## Install

In Claude Code, add this repository as a marketplace, then install any plugin from it:

```
/plugin marketplace add bl6420-rgb/ray-claude-plugins
/plugin install drawing-set-qc@ray-claude-plugins
```
