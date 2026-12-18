# Orbit — Space Quiz

A ten-question quiz about space exploration, with instant answer feedback, a progress bar, and a final score.

## Play

Open `index.html` in a browser. No installation, server, or dependencies are needed.

The online quiz is published at https://refinedskills.github.io/space-quiz/.

Choose an answer for each question, then select **Next question**. At the end, view your results or select **Explore again** to restart. You can also use Tab and Enter to navigate and play.

The quiz follows your system's light or dark color scheme and reduced-motion preference.

## Customize

The questions, styles, and quiz logic are all in `index.html`. Each entry in the `questions` array contains a question, four answers, a zero-based `correct` answer index, and a fact shown after answering. If you change the number of questions, update the score denominators and progress bar maximum to match.

## Deployment

GitHub Actions deploys the site to GitHub Pages whenever changes are pushed to `master`. The deployment workflow can also be started manually from the Actions tab.
