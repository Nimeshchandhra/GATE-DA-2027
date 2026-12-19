# GATE DA 2027 study workspace

A browser-based study planner for the GATE Data Science and Artificial Intelligence paper. Watch a lecture, attach a note to a timestamp, practice questions and track revision progress from one workspace.

**HTML · CSS · JavaScript · Browser storage · Python local server**

## Start studying

Run the launcher from the repository root with Python 3.

```sh
python serve.py
```

The [launcher](serve.py) opens the site in your browser, starting at [localhost:8000](http://localhost:8000/index.html) and trying another port if needed. Stop it with Ctrl+C.

1. Pick a subject and open a lecture in theater mode. Use **Alt + →** or **Alt + ←** to move between lectures.
2. Save a timestamped note and mark the lecture as watched.
3. Open the practice area to work through single-choice, multiple-select or numerical questions. Review the solution and try the scientific calculator.
4. Export notes or progress before clearing your browser data. Keep using the same browser and port to access saved progress.

The bundled handbooks are available locally. Embedded videos require internet access.

## Inside the application

| Component | Responsibility |
| --- | --- |
| [Application](assets/js/app.js) | Navigation, study views and progress |
| [Player](assets/js/player.js) | Lecture playback and study controls |
| [Quiz](assets/js/quiz.js) | Answer checking and explanations |
| [Calculator](assets/js/calculator.js) | Scientific calculations and memory functions |
| [Curriculum data](data/subjects.js) | Subjects, chapters and lecture references |

<details>
<summary>Curriculum inventory · 9 subject groups, 59 chapters and 279 lectures</summary>

| # | Subject | Chapters | Curated Lectures | Official Handbook PDF |
|---|---|:---:|:---:|:---:|
| 1 | **Calculus & Optimization** | 7 | 18 | `books/GATE_DA_CALCULUS_OPTIMIZATION.pdf` (3.0 MB) |
| 2 | **Matrices & Linear Algebra** | 8 | 21 | `books/GATE_DA_MATRICES_and_LINEAR_ALGEBRA.pdf` (2.2 MB) |
| 3 | **Vector Spaces & Advanced LA** | 4 | 12 | `books/GATE_DA_VECTOR_SPACES_and_LINEAR_ALGEBRA.pdf` (2.0 MB) |
| 4 | **Probability & Statistics** | 8 | 41 | `books/GATE_DA_PROBABILITY_STATISTICS.pdf` (3.1 MB) |
| 5 | **Machine Learning - Supervised** | 7 | 50 | `books/GATE_DA_MACHINE_LEARNING_SUPERVISED.pdf` (3.3 MB) |
| 6 | **Machine Learning - Unsupervised** | 4 | 11 | `books/GATE_DA_MACHINE_LEARNING_UNSUPERVISED.pdf` (3.6 MB) |
| 7 | **Database Management Systems (DBMS)** | 9 | 68 | `books/GATE_DA_DBMS.pdf` (11.2 MB) |
| 8 | **Data Warehousing & Data Mining** | 4 | 21 | `books/GATE_DA_DATA_WAREHOUSING.pdf` (4.4 MB) |
| 9 | **Programming in Python & DSA** | 8 | 37 | `books/GATE_DA_PYTHON.pdf` (3.8 MB) |
| **TOTAL** | **9 Subjects** | **59 Chapters** | **279 Lectures** | **~36.6 MB of offline textbooks** |

</details>

## Sources and scope

This independent study project adapts the layout and curriculum of [GateXAIML](https://gatexaiml.in/). Its lecture links and handbook materials come from external sources. Credit for those resources belongs to their respective creators. The calculator is a practice implementation modeled on the exam interface. Consult the exam organizer for current syllabus and exam rules.
