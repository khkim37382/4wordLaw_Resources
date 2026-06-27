# Socratic Cold Call Simulator Claude Skill

This is a custom Claude Skill for pre-law and law students who want to practice law-school cold calls ethically.

## What it does

The skill turns a legal case, opinion, statute, or doctrine into a Socratic cold call simulation. It asks one question at a time, evaluates the student's answer, and follows up with harder or narrower questions.

## Modes

- Chill mode: beginner-friendly and supportive
- Normal professor mode: realistic law-school practice
- Brutal professor mode: intense and skeptical, but still respectful

## Ethical design

This skill is not designed to write a full case brief or complete graded work for the student. It requires the student to attempt answers first, then gives feedback, hints, and follow-up questions.

## Files

- `skill.md`: main Claude Skill instructions
- `resources/modes.md`: mode behavior guide
- `resources/question_ladder.md`: Socratic question progression
- `resources/feedback_rubric.md`: answer evaluation rubric
- `resources/session_templates.md`: reusable session language
- `resources/example_prompts.md`: sample user prompts

## How to use

Upload this ZIP as a custom Claude Skill. Then prompt Claude with something like:

> Use the Socratic Cold Call Simulator skill to cold call me on Palsgraf in normal professor mode.

or:

> Here is my assigned case excerpt. Use brutal professor mode and ask me one question at a time.
