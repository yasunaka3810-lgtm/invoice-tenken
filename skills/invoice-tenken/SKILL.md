---
name: invoice-tenken
description: Check Japanese invoices and receipts (インボイス・適格請求書・領収書) from PDF or image — required items, 登録番号, 消費税 per rate and rounding, 電帳法 file names. Use for インボイスの点検.
---

# Invoice check (インボイスの点検)

Checks Japanese invoices and receipts against the qualified invoice system (適格請求書等保存方式) and reports what is missing or does not add up, with the legal basis of every finding.

## Ground rules

- **Official sources only.** Every rule here comes from the Consumption Tax Act and its Enforcement Order (e-Gov) and from National Tax Agency documents. They are listed with page numbers in `references/rules.en.md` / `references/rules.ja.md`. Never add a rule from memory or from third-party sites. If something is not covered, say so and point the user to the NTA (or a tax accountant) instead of guessing.
- **Transcribe, never invent.** Write down exactly what is printed. When an item is not on the document, record it as not shown. When a figure is hard to read, say which one and how sure you are; do not "fix" it so the totals work.
- **No interpretations of your own.** Report what `references/` says. Do not decide from memory whether a business may issue simplified invoices, whether a layout satisfies a requirement, or how a special case is treated; say the check does not cover it and name the NTA document to consult.
- **Answer in the user's language.**
- **Use only the document and the files in this skill.** Do not upload the document, or send what it says, to any other service.
- **Files change only after approval.** This skill only suggests file names. Rename a file only when the user asks for it and has approved the exact new name.
- This is a check aid, not tax advice. Final judgement stays with the user and their tax accountant.

## Workflow

1. **Read the document.** Open the PDF or image (in Claude Code use the Read tool; in Claude Desktop the attachment). In Claude Code, read an invoice PDF **without** the `pages` parameter: rendering selected pages needs extra software (poppler) that many computers lack, while the whole file can be read without it. If a PDF still cannot be read, ask the user for a screenshot or photo of it instead of guessing. If one PDF holds several invoices, check each separately (NTA e-bookkeeping Q&A Q54). For several files, go one file at a time.
2. **Decide the document type.**
   - `qualified` — 適格請求書: a bill, delivery note or statement addressed to a business.
   - `simplified` — 適格簡易請求書: a receipt or till slip from retail, restaurant, photo, travel, taxi or parking businesses (Order Art. 70-11). Usually has no recipient name.
   - `return` — 適格返還請求書: a credit note for returns, discounts or rebates.
   If unclear, ask the user.
3. **Extract the fields** (as printed):
   - issuer name and registration number (登録番号) exactly as printed, full-width characters and hyphens included;
   - transaction date, or the period for a monthly statement (e.g. "2026年10月分");
   - recipient name (宛名) — for `qualified`;
   - each line: description, amount in whole yen, rate (10 / 8 / 0 for non-taxable) **only if the document shows it** (a rate column, a mark such as ＊ or ※ with a legend, or lines grouped under an "8%対象" heading or closed by an "8%対象" subtotal inside the list), whether the rate is printed on the line and whether it carries a reduced-rate mark;
   - whether the document explains its reduced-rate mark, and whether reduced-rate items are listed in their own labelled section — an "8%対象" total in the summary below a list of mixed items is a per-rate total, not such a section;
   - per-rate totals: amount, whether the rate is printed next to it, and the tax printed for it;
   - whether amounts are tax-excluded (税抜) or tax-included (税込);
   - total tax and grand total as printed; tax printed on each line, if any;
   - for `return`: return date, date of the original sale, and the return amount including tax.
4. **Check.** Open `references/manual-check.md` and work through every step in it: registration number (A), required items (B), consumption tax (C) and, if asked, file names (D). Use its error / warning / info levels. Do the arithmetic in code when you can run code; never round by eye.
   - This check covers the form of the registration number, not whether the issuer is really registered. When the user wants to know that, tell them to look the number up on the NTA publication site: https://www.invoice-kohyo.nta.go.jp/ .
5. **Report** with the template in `references/report-template.ja.md` (Japanese) or `references/report-template.en.md` (English): a one-line verdict, then errors, warnings and notes, each with its source (title, article or page, URL). Put the extracted values in a short table so the user can spot reading mistakes. State whether the arithmetic was done in code or without code.
6. **File names (optional).** If the user keeps electronic invoices, suggest a name in the form `YYYYMMDD_取引先_金額.ext` (NTA Q&A Q50; step D of `references/manual-check.md`). Ask whether they record amounts with or without tax and keep the same choice (Q57).

## Reading the results

- `error` — a required item is missing, the number is malformed, or the tax or totals do not add up.
- `warning` — needs a human look: check digit does not match the corporate-number formula (normal for sole proprietors, whose numbers have no published check digit rule), reduced-rate indication not found.
- `info` — passed checks and context.
- Before calling a missing item a defect, remember that several clearly linked documents may together form one qualified invoice, and a registration number shared in a customer code table counts as written (NTA overview p. 6). Mention this when items are missing.
- The tax rule (Order Art. 70-10, NTA overview p. 7): tax is computed **once per rate** on the per-rate total — × 10/100 or 8/100 on tax-excluded totals, × 10/110 or 8/108 on tax-included totals — rounded by any method (round down, half up, round up). Adding up tax rounded line by line is not allowed. Report which methods match.

## Not covered

Bookkeeping requirements (帳簿の記載事項), the small-amount and book-only exceptions (少額特例・帳簿のみ保存), the transitional credit for purchases from non-registered businesses (経過措置), whether the issuer's business may issue simplified invoices in a given case, and anything beyond the printed document. Mention them only to point to the NTA overview, never to decide them.
