# ISYE 371: Operations Research: Probabilistic Models

**Website:** https://zworie.github.io/ISYE371-Sp26/

Open course materials from ISYE 371 as taught in Spring 2026 by Dr. Ziteng Wang, Department of Industrial and Systems Engineering, Northern Illinois University.

ISYE 371 is an undergraduate introduction to probabilistic models in operations research. It covers inventory under uncertainty, Bayesian inference, decision analysis, Markov chains, Markov decision processes and queuing systems. The course uses Python in Google Colab and integrates generative AI tools for code and computation, so that class time goes to formulating models, checking them and interpreting their results.

## Contents

| Folder | What it holds |
|---|---|
| [`syllabus/`](syllabus/) | The Spring 2026 syllabus (public edition) |
| [`lectures/`](lectures/) | One folder per unit: lecture notes, Colab notebooks, figures, slides and handouts |
| [`homework/`](homework/) | Seven homework sets and one starter notebook |
| [`exam-prep/`](exam-prep/) | Prep guides for the midterm and the final |
| [`project/`](project/) | Course project requirements and ten case studies |
| [`REFERENCES.md`](REFERENCES.md) | The textbooks, papers and software cited in the materials |

Every Markdown document (`.md`, for reading on GitHub) has a PDF copy for download. Notebooks (`.ipynb`) open in Google Colab. Three Week 1 and Week 3 handouts and the closing slides are provided as PDF only.

## Schedule

| Weeks | Topic | Materials | Homework |
|---|---|---|---|
| 1–2 | Inventory: from EOQ to probabilistic models | Notes, simulation guide and notebook, newsvendor handout, in-class exercise | HW1, HW2 |
| 3–4 | Probability review and Bayesian modeling | Notes, notebook, exercise notebook, two probability-review handouts | HW3 |
| 4–5 | Decision analysis | Notes, lab notebook | |
| 5–8 | Markov chains | Four sets of notes, three notebooks, supplement | HW4, HW5 |
| 8 | Midterm | Midterm prep guide | |
| 10–11 | Markov decision processes | Four sets of notes, four notebooks | HW6 |
| 12–14 | Queuing systems | Six sets of notes, six notebooks, TSA case discussion with notebook | HW7 |
| 15 | What now? Continued learning in OR | Notes, slides | |
| 17 | Final (MDPs and queuing) | Final prep guide | |

## For students and self-learners

1. Start with the syllabus.
2. In each unit, read the notes, then run the companion notebook. Open a notebook in Colab through `https://colab.research.google.com/github/zworie/ISYE371-Sp26/blob/main/<path>.ipynb`. Nothing is installed on your computer, and the notebooks use only standard Python libraries (NumPy, SciPy, pandas, Matplotlib).
3. Each set of notes ends with practice problems. The homework sets and the project cases are for practice. Solutions are not published.

## For instructors

- Each unit pairs Markdown lecture notes with a Colab notebook that follows the notes section by section: problem statement, code, interpretation.
- AI use is permitted and integrated. Students disclose the tool and model they used and share the full chat history; the syllabus states the policy.
- Homework solutions, exams, practice exams and their keys, and the worked answers to in-note practice problems are withheld to protect assessment integrity. Instructors who wish to adopt the course may contact the author.

## What this public edition omits

Homework solutions and keys; the midterm and final exams, the practice exams and their keys; worked answers to the practice problems in the notes (removed from four notebooks); case-study solutions and the instructor's case-difficulty notes; instructor teaching notes inside the lecture notes; student work and grades; textbook files, publisher slides and solution manuals; and the course overview and final-review slide decks. Course logistics (dates, deadlines) are kept as an archive of how the course ran; the learning management system is referred to as "the course LMS."

## AI assistance

These materials were prepared by the instructor with the assistance of Claude (Anthropic); a few Week 1 and Week 3 handouts were drafted with Google Gemini or ChatGPT (OpenAI). Each document carries a disclosure statement naming the tool. The instructor is responsible for all content and any errors.

## Sources and citation

The textbook is Taha, *Operations Research: An Introduction* (11th ed.), and the optional text is Hillier & Lieberman, *Introduction to Operations Research* (11th ed.). No textbook content is reproduced. Each lecture note ends with a Sources section; the full list is in [REFERENCES.md](REFERENCES.md).

To cite these materials: Wang, Z. (2026). *ISYE 371: Operations Research: Probabilistic Models, Spring 2026 course materials.* Northern Illinois University.

## License

Course content (text, figures, PDFs) is licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0](LICENSE-CONTENT.md). Code in the notebooks is licensed under the [MIT License](LICENSE). The Northern Illinois University name and logo are trademarks of Northern Illinois University and are not covered by either license. Google Colab is a product of Google LLC.

## Contact

Dr. Ziteng Wang · zwang3@niu.edu · Northern Illinois University

## Updating the website (maintainer notes)

The site is plain HTML generated from the Markdown files and served by GitHub Pages
(Settings → Pages → Deploy from a branch → `main` / root).

```bash
pip install pypandoc_binary pyyaml   # once; provides pandoc and a YAML reader
python3 tools/build.py                # regenerates index.html and every *.html page
```

- Everything specific to this course (title, home-page text, weeks, homework, resources) is in
  `course.yml`. To add material, put the file in the right folder and add an entry there.
- `tools/build.py` and `assets/` are the shared site engine from
  [zworie/course-site-template](https://github.com/zworie/course-site-template); avoid course-specific edits there.
- `.gitignore` and `tools/build.py` both block files whose names look like solutions, keys or exams.

