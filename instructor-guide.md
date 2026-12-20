# Instructor Guide

This guide is for instructors, TAs, and staff who want to use or adapt this course.

## What this course is

A basic, reusable lab-report course written in Markdown. It is designed to live in a GitHub repository and be linked from UNR WebCampus (Canvas).

Current version is built around BIOL 251 microbiology lab-report expectations, but the structure is general.

## How to use it

### Option A: Link to GitHub (fastest)

1. Put this folder in a GitHub repository.
2. Enable GitHub Pages (Settings -> Pages -> deploy from branch).
3. In WebCampus, add each module as an External URL in a Module.
4. Keep the README or Course Outline as the landing page.

Good for: quick sharing, easy updates.

### Option B: Copy into Canvas pages

1. Open a module `.md` file.
2. Copy the content into a Canvas page.
3. Check headings, tables, and links after pasting.
4. Add the ESL quick reference as a separate Canvas page students can open while writing.

Good for: a fully Canvas-native experience.

### Option C: Use as a reference handout

Link only the [Revision Checklist](modules/08-revision-checklist.md), [ESL quick reference](resources/esl-quick-reference.md), and [Lab-report template](resources/templates/lab-report-template.md).

Good for: courses that already have their own writing instruction.

## Suggested WebCampus module layout

- **Start here:** Course Outline / Orientation
- **Writing the report:** Modules 01-06
- **Language support:** Module 07 + ESL quick reference + Glossary
- **Before you submit:** Revision checklist + Template
- **Course rubric:** your course-specific rubric (PDF or Canvas page)

## Adapting for another course

When adding a new course (e.g., chemistry, physics), do not rewrite the whole course. Add course-specific pieces:

1. Add the rubric to `rubrics/<course-name>/`.
2. Create `rubrics/<course-name>/README.md` with:
   - course name and number
   - assignment name
   - required sections
   - formatting rules (page limit, font, spacing, citation style)
   - grading highlights
   - due date pattern / peer review notes (if useful)
3. Update [resources/rubric-alignment.md](resources/rubric-alignment.md) with the new rubric.
4. If the course has special requirements (e.g., lab notebook style, APA only, significant figures), add a short note in the relevant module under "Course-specific notes."

## ESL support principles

The goal is to support clear scientific writing, not to "perfect" every student's English.

- **Be explicit.** Name the genre rules (past tense in Methods, no claims beyond data).
- **Give models.** Sentence frames help students start without copying full reports.
- **Separate language from ideas.** A student can have a good hypothesis and need grammar support.
- **Teach tone.** Scientific writing is cautious and evidence-based.
- **Avoid deficit language.** Use "ESL support" or "language support," not "bad English."
- **Allow drafting.** Peer review and revision help ESL writers improve clarity.

## Academic integrity note

The BIOL 251 rubrics include strict rules about plagiarism and generative AI use. If you adapt this course, make the local course policy clear. Students need to know:

- what counts as their own work
- whether AI tools are banned, limited, or allowed for specific tasks
- how to cite sources and paraphrase correctly
- what the penalty is for plagiarism or unauthorized AI use

## Accessibility and clarity

- Use plain headings and short paragraphs.
- Define new terms the first time they appear.
- Keep sentence frames optional ("you can use") not mandatory scripts.
- Provide examples that are easy to adapt.
- When adding images, include alt text.

## Repository maintenance

- Keep module file names stable so WebCampus links do not break.
- Use relative Markdown links.
- Put course-specific rubrics in `rubrics/<course>/`.
- Record major changes in a changelog (add `CHANGELOG.md` when the project grows).
- Add a license before encouraging reuse outside UNR.
