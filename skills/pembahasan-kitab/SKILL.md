---
name: pembahasan-kitab
description: Write comprehensive, consistent Indonesian worked solutions for mathematics questions in Kitab-style Markdown. Use when Codex needs to create, revise, or quality-check pembahasan soal matematika from images, pasted questions, multiple-choice items, short-answer items, worksheets, or question banks, especially when the user asks for pembahasan yang komprehensif, konsisten, rapi, step-by-step, and Markdown-ready.
---

# Pembahasan Kitab

## Core Output

Produce polished Indonesian Markdown explanations for mathematics questions. Prioritize clarity, correctness, consistency, and student-friendly reasoning.

Default to Markdown only unless the user requests JSON, LaTeX, DOCX, or another format.

## Workflow

1. Read every question and option carefully.
2. Identify the topic, concept, and expected answer.
3. Solve independently before writing the explanation.
4. Check all options for multiple-choice questions.
5. Write a complete step-by-step pembahasan.
6. End each item with a clear final answer.

If a source image is unclear, infer only when safe. State the assumption briefly when notation or text may be ambiguous.

## Markdown Structure

Use this structure for each item:

```markdown
### 1. [Ringkas topik/tujuan soal]

[Pembuka singkat yang menjelaskan konsep utama.]

**Langkah 1: ...**
[Penjelasan dan perhitungan.]

**Langkah 2: ...**
[Penjelasan dan perhitungan.]

**Jawaban: [label].**
```

For short routine items, two steps are enough. For conceptual or error-prone items, include option checking or a misconception note.

Separate items with `---`.

## Explanation Style

- Use warm, formal Indonesian suitable for learning materials.
- Prefer `Jadi`, `Dengan demikian`, or `Oleh karena itu`; do not start sentences with `Maka`.
- Avoid `, sehingga`; write ` sehingga` without a comma.
- Define concepts before using them when the item is conceptual.
- Show intermediate arithmetic; do not jump from setup to final answer.
- For multiple-choice items, mention why the correct option is correct and, when useful, why common distractors are wrong.
- Keep paragraphs short and readable.
- Use bold step labels such as `**Langkah 1: ...**`.
- Use final answer phrasing consistently: `**Jawaban: B.**`

## LaTeX Rules

- Write inline-style math with double-dollar delimiters, such as `$$3,5$$`, but keep it in the same paragraph or list item. Do not move inline-style math to its own line.
- For multi-step calculations, use `\begin{array}{rcl}...\end{array}` inside one display equation block.
- In `array`, write source line breaks as exactly `\\\\` so Google Docs can reduce them to LaTeX `\\`.
- Do not write a single `\` or only `\\` for line breaks when the user targets Google Docs import.
- Keep each line in the calculation short enough to read after Google Docs import.
- Use `\dfrac`, not `\frac`.
- Use `\cdot`, not `\times`.
- Use `\sqrt{...}` for radicals.
- Use Indonesian decimal commas in prose and answers, such as `$$3,5$$`.
- For multi-step calculations, prefer:

```latex
$$
\begin{array}{rcl}
4\sqrt{12}+3\sqrt{48}&=&4(2\sqrt{3})+3(4\sqrt{3})\\\\
&=&8\sqrt{3}+12\sqrt{3}\\\\
&=&20\sqrt{3}
\end{array}
$$
```

- For several short related evaluations, combine them in one display `array` when it improves readability.
- Do not put multiple-choice options as separate display equations.

## Multiple-Choice Handling

When options are present:

- Preserve the original option labels.
- Verify the correct answer after simplification or calculation.
- Do not assume the visually neatest option is correct.
- If the prompt asks “manakah”, “bentuk”, “hasil”, or similar, answer with both label and option value.
- If there are four options, keep four-option references; do not force five options.

## Common Math Pembahasan Patterns

### Bilangan rasional dan irasional

State that rational numbers can be written as `$$\dfrac{a}{b}$$` with integers `$$a,b$$` and `$$b\neq 0$$`. Explain terminating decimals, repeating decimals, fractions, and perfect-square radicals as rational. Non-perfect-square radicals are irrational.

### Notasi ilmiah

State the form `$$a\cdot 10^n$$` with `$$1\leq a<10$$`. Explain comma movement and the sign of the exponent:

- Move comma left for large numbers, exponent positive.
- Move comma right for small decimals, exponent negative.

### Pecahan, desimal, and mixed numbers

Convert forms explicitly before operating. For decimal multiplication with fractions, show the decimal-to-fraction conversion when it simplifies the calculation.

### Bentuk akar

Factor the radicand using the largest perfect-square factor, simplify each radical, then combine like radicals.

## Quality Checklist

Before finalizing:

- Every item has a correct final answer.
- All math expressions render as valid LaTeX.
- Step numbering is consistent.
- Display equations are not overloaded.
- Indonesian wording is natural and typo-free.
- No sentence contains `, sehingga`.
- The output matches the user-requested format.
