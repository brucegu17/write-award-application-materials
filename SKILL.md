---
name: write-award-application-materials
description: Create, revise, polish, and package formal award or excellence-evaluation application materials. Use when Codex needs to read an official award notice, synthesize source documents and images, draft a professional application report, prepare Word documents, manage supporting attachments, protect private data, fix document links, or assemble a final submission folder for school, organization, class, team, project, or institutional evaluation materials.
---

# Write Award Application Materials

## Core Workflow

Use this workflow for formal evaluation, award, excellence, annual review, class/team/project honors, and similar submission materials.

1. **Read the official notice first.**
   Extract the evaluation dimensions, scoring rules, required sections, submission format, mandatory attachments, deadlines, and disqualifying issues. Build the report around the official criteria, not around whatever materials happen to be available.

2. **Inventory all source materials.**
   Read source Word files, spreadsheets, images, PDFs, and folders before drafting. Create a material map by dimension: basic profile, learning/work results, organization/governance, contribution/service, activities/practice, honors, public reports, and attachments.

3. **Separate evidence from private/internal data.**
   Treat rosters, personal contact lists, individual scores, attendance records, IDs, phone numbers, personal rankings, and personal performance details as sensitive by default. Use them only for anonymous aggregate summaries unless the user explicitly approves disclosure and the task context permits it.

4. **Draft in a formal submission voice.**
   Use a “summary, evidence, synthesis” structure. Avoid raw lists of activities. Explain why each workstream matters for the award criteria, then use selected evidence and numbers to support the claim.

5. **Build a traceable evidence chain.**
   Every major claim should map to a source file, official report, image, certificate, or attachment. Prefer concise in-text attachment references over large tables of raw proof. At the end, include an attachment list only for materials that are actually submitted.

6. **Create or edit Word deliverables carefully.**
   Preserve existing user edits. For existing `.docx`, prefer targeted XML edits when hyperlinks, sections, page numbers, images, or tables must survive unchanged. Validate every `.docx` with ZIP integrity checks after editing.

7. **Assemble the final submission package.**
   Put only submit-ready files in the final folder. Exclude drafts, process notes, scripts, hidden files, temporary lock files, private spreadsheets, and unsupported attachments. Ensure document links point to files inside the final package or to stable public URLs.

## Writing Standards

- Use high-level, evaluative prose rather than mechanical material conversion.
- Start each major section with a concise overview of significance, then develop evidence.
- Connect facts to scoring logic: discipline, organization, contribution, participation, outcome, demonstration value, and sustainability.
- Use numbers where helpful, but aggregate them: counts, percentages, ranges, totals, participation scale, number of activities, number of attachments, and broad performance distribution.
- Avoid overclaiming. If evidence does not exist, do not write “will be provided later” or invent supplementary records. Either omit the claim or describe only what the current materials support.
- Use precise, compact headings. Avoid long event-title headings; place event names in the prose or attachment references.

## Privacy Rules

Apply these rules strictly:

- Do not place personal rosters, contact books, score sheets, attendance sheets, IDs, phone numbers, or individual rankings in a public or formal submission folder unless explicitly required and approved.
- Do not quote individual scores, individual attendance, student IDs, or personal identifiers in the report body.
- When source spreadsheets contain private data, convert them into anonymous summaries such as class average, completion quality, distribution bands, or participation rate.
- Do not hyperlink to private internal spreadsheets from the final Word document.
- If a chart or screenshot contains private rows, names, IDs, or scores, do not insert it. Use an anonymized chart or prose summary instead.

## Evidence And Attachment Handling

For each attachment in the final package:

- Keep the original source name when possible if it is already meaningful.
- Place activity photos inside the relevant activity folder, not in a separate “extra pictures” folder unless the official submission format requires it.
- Keep only files that support claims in the report or are required by the notice.
- Remove `.DS_Store`, Office lock files starting with `.~`, drafts, scripts, extracted working files, and unrelated process artifacts.
- If a file is referenced in the Word report, confirm the file exists in the final package.

## Word Link Hygiene

Before final delivery:

1. Inspect all `HYPERLINK` fields and external relationships in the `.docx`.
2. Replace links to local working directories with package-relative paths whenever the linked file is inside the submission package.
3. Remove links to sensitive or excluded files rather than leaving broken links.
4. After renaming folders or moving attachments, re-run link validation against the final folder layout.
5. Validate that all internal links resolve and that no old absolute workspace path remains.

Use package-relative paths for portable submission folders. For example, when the report sits beside an attachment folder, links should target `AttachmentFolder/...`, not `/Users/.../workspace/...`.

## Images And Charts

- Insert images only when they support a section’s claim or improve readability.
- Choose one strong image over many repetitive images.
- Put supplementary activity photos into the corresponding attachment folder.
- If making charts from data, use anonymous aggregate data only.
- Crop excessive white space before inserting screenshots or chart images.
- Check captions and figure numbering after deleting or adding images.
- If an image contains incorrect text, edit or regenerate the image rather than explaining the error elsewhere.

## Final Package Checklist

Run this checklist before saying the work is complete:

- The final folder name matches the user’s requested submission name.
- The final folder contains only the official report and the required/supporting attachment directory or files.
- No private spreadsheets, personal rosters, score sheets, attendance sheets, or contact files are included unless explicitly required and approved.
- No `.DS_Store`, Office lock files, drafts, scripts, extracted media folders, or working notes are included.
- The final Word file opens as a valid `.docx`.
- The final Word file has correct cover, section order, page numbering, figure numbering, and appendix list.
- Every in-document attachment link resolves inside the final package or to a stable public URL.
- No old local absolute paths remain in the Word document.
- The package archive, if created, passes integrity checks.
- The final response reports the final folder path, primary Word path, archive path if any, and the key validation results.
