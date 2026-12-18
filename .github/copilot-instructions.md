# Space quiz

- Keep the quiz self-contained in `index.html`; it must work directly from a file, without a server or dependencies.
- Each `questions` entry has a question, four answers, a zero-based `correct` index, and a fact. The displayed score denominators and progress bar maximum are fixed at 10; keep them consistent with the question count.
- `showQuestion` renders answers, `selectAnswer` locks the question and updates feedback, score, and progress, and `showResults` shows the score-based reaction.
- Preserve keyboard navigation and focus transitions, the live feedback region, the accessible progress bar, and reduced-motion support.
- Preserve the centered narrow layout and light/dark theme controlled by `prefers-color-scheme`.

## Browser checks

Open `index.html` directly in a browser. For a focused check, answer one question incorrectly and confirm the feedback identifies the correct answer, the score stays unchanged, and progress advances once. For an end-to-end check, use Tab and Enter to complete all ten questions, verify feedback and score changes, and check the results screen and restart.
