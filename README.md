# ControlGuard: Control & Issue QA Prototype (synthetic data)

A small tool that reviews the quality of bank control descriptions and issue records, the way a second-line risk reviewer would, and keeps a human in charge of the final call.

## Problem
Control descriptions and issue records are often vague ("someone checks sometimes"). That makes controls hard to test and issues hard to close. Reviewing them by hand is slow and inconsistent.

## What it does
- Scores **300 synthetic bank controls** against a 5-rule rubric: owner, frequency, evidence, system, vague wording
- QA-checks **150 synthetic issues** for: missing owner, severity lower than impact, due date longer than the allowed window, overdue, root cause that is only a symptom, and a vague remediation plan
- Flags controls rated **Effective** that still carry open **High/Critical** issues (a rating inconsistency a reviewer would challenge)
- Excel dashboard: defect trends, residual-risk heatmap, open issues by severity

![Dashboard](dashboard.png)

## Data
100% synthetic, generated in the notebook. Some controls are deliberately written badly, and those planted defects act as an answer key. No real bank or customer data.

## Results
- **220 of 300 controls (73%)** flagged Needs fix. Most common defects: no evidence (81), no frequency (79), no owner (74), vague wording (58), no system (47)
- **83 of 150 issues are open and 54 are overdue.** Most common issue-record problems: vague plan (88), overdue (54), no owner (47), due date too long (22), symptom instead of root cause (18), under-rated severity (17)
- **4 controls rated Effective** still carry open High/Critical issues
- **Tool vs my own hand labels on 50 controls: 80% agreement (40 of 50)**
  - The tool flagged all 25 controls I labelled Needs fix
  - All 10 disagreements were the tool being stricter than me: it requires evidence (9 cases) or the system name (1 case) in the control description, and I did not
  - Open question this raises: should a control description state what proof is kept, or is that a separate field? I would make this a setting in the tool

## How I labelled
I judged each control by one question: *could a tester test this tomorrow?* That needs a named owner, a clear frequency, a specific action, and (for the tool) evidence. I labelled blind, without looking at the tool's answer, and re-checked my plain mistakes after a first pass.

## Limitations
- Synthetic data: the tool finds every planted defect because I wrote both the defects and the rules, so that test proves little
- Keyword rules miss meaning. For example, "files it in the safe" is real evidence but is not recognised
- Severity due-date windows (Critical 30, High 60, Medium 90, Low 180 days) are teaching values, not bank standards
- 50 labels is a small sample, labelled by one person

## Human in the loop
Findings are suggestions. A reviewer accepts or overrides each one.

## How to run
1. Upload `ControlGuard.ipynb` to [Google Colab](https://colab.research.google.com) (File > Upload notebook)
2. Run the cells in order (Shift+Enter)
3. The last cell downloads `ControlGuard_Output.xlsx`

## Files
- `ControlGuard.ipynb`: notebook (data generation, scoring, issue QA, export)
- `ControlGuard_Output.xlsx`: scored controls, QA'd issues, summaries and dashboard
- 
