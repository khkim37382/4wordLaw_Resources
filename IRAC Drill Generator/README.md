# IRAC Drill Generator Claude Skill

This is a custom Claude Skill for pre-law and law students who want ethical IRAC practice.

## What it does

The skill generates short fictional legal fact patterns and asks the student to identify:

1. Issue
2. Rule
3. Application
4. Conclusion

It requires the student to attempt the answer first. After the student responds, it grades the answer, explains mistakes, and gives a follow-up drill or revision prompt.

## What it is not for

This skill is not for writing graded assignments, take-home exams, or final submissions. If a student is working on graded material, the skill should switch into tutoring mode and ask guiding questions instead of giving a final answer.

## Suggested upload structure

Upload this folder as a ZIP to Claude custom skills.

The main instructions are in `skill.md`. An uppercase `SKILL.md` copy is also included for compatibility.

## Suggested student prompt

"Use the IRAC Drill Generator skill. Give me a beginner torts drill and don't give me the answer until I try."
