---
name: case-bundle-assembler
description: Assemble, verify, and package document bundles for disputes, claims, complaints, and investigations — master PDF with bookmarks, source map, redaction check, contents page. Use when compiling evidence for a claim, building a document production for a dispute, or packaging records for a third party.
---

# Case bundle assembler

When a dispute or claim needs documents, the deliverable is a **bundle**: one
master PDF, internally consistent, with a contents page and source map so a
stranger can navigate it. This is the assembly and verification method.

## Bundle anatomy

```
case-name/
  00-contents.pdf          # cover + numbered contents page + source map
  01-correspondence/       # original files, named by date+sender
  02-evidence/             # supporting documents
  03-financials/           # invoices, statements, payment proofs
  master-bundle.pdf        # everything merged, bookmarked, paginated
  source-map.csv           # file -> pages -> sha256 -> origin
```

## Assembly method

### 1. Collect originals
- Get the ORIGINAL files (PDFs, emails as .eml/.msg, screenshots). Never
  rebuild a document from memory — the original is the evidence.
- Name files `YYYY-MM-DD_sender_subject.ext` at intake — renaming later
  breaks the chain of custody narrative.

### 2. Contents page
Generate a numbered contents page listing every document: number, title,
date, source, page count. This is the first thing the reviewer sees —
it sets the "this is organized" impression.

### 3. Merge with structure
- Merge in logical order (chronological for disputes, by issue for claims).
- Add a bookmark per document → PDF outline. Reviewers navigate by
  bookmarks; without them your 200-page bundle is a wall.
- Continuous page numbers across the whole bundle; note the offset in the
  contents page ("Doc 3 starts at bundle page 14").

### 4. Source map
CSV with: `bundle_page_start, bundle_page_end, original_filename, sha256,
source_system, received_date`. This is your integrity proof — anyone can
verify a page range against the original hash.

## Verification checklist (before sending)

- [ ] Every file in source-map appears in the bundle (count check)
- [ ] No file appears twice (duplicate intake is common)
- [ ] Page count in contents page = actual bundle pages
- [ ] Bookmarks resolve to correct documents
- [ ] sha256 of each original matches source-map
- [ ] **Redaction check**: search the merged PDF for the other party's
      privileged info, your internal notes, unrelated personal data
- [ ] No `.eml` files sent raw if recipient needs PDF — convert but keep
      originals in the source folder

## Redaction rules

- Redact BEFORE merging, not after — merged-then-redacted risks missed layers.
- Tools: PDF redaction (burn-in, not just overlay), image redaction for
  screenshots.
- After redaction, re-verify: extract text from the "redacted" PDF — if the
  text is still extractable, the redaction failed.
- Document what was redacted and why in a `redactions.log` — you may need
  to un-redact for your own records later.

## Delivery

- Share as a single PDF (bundles > ~50MB: split by section, keep source-map
  consistent across volumes).
- Include a one-page cover letter: what the bundle is, how it's organized,
  what you're asking for. The bundle proves; the letter frames.
- Keep the working folder — if the dispute escalates, you rebuild from
  originals, not from the bundle.

## Anti-patterns

- Sending originals unorganized ("here are 40 emails, good luck")
- Bundles without a contents page (reviewer can't navigate)
- Rebuilt/re-typed documents presented as originals
- Redaction by covering with white boxes in Word (text still extractable)
- No source map (can't prove provenance if challenged)
