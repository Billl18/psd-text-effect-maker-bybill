# PSD Text Effect Maker Bybill — Agent Rules

1. Read `GEMINI.md` and `Skill/text_effect/SKILL.md` before building any Text Effect PSD.
2. Never compile C++ (`cmake`/`ninja`) during a task session.
3. Run Patchy only via `python3 scripts/run_patchy.py scratch/<job>.js`.
4. Avoid inline `python3 -c`, `bash -c`, `eval`, or shell chaining (`&&`/`;`).
5. Match the reference angle/depth/outline ratios at 4K with 1:1 Smart Object, `blue` controller at row #1, `linkGroup: 1`, and `Presentation Labels` group outside the Smart Object.
6. User prompt instructions always take precedence over defaults.
