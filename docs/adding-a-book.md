# Adding a Book's Lab Repository

1. Create the book repository from `templates/book-lab-repo/` and name it `ai-adoption-<platform>-playbook`.
2. Build and test the labs in that repository; publish it.
3. In this repository: `git submodule add ../ai-adoption-<platform>-playbook books/book-NN-<platform>`.
4. In `series/books.yaml`, set the book's status to `labs-active` and set `submodule_path`.
5. Run `python scripts/check_series.py --run-tests` and commit.

## Lab layouts
The default `series` layout uses `chapter-NN/lab-NN-slug` folders with `starter/`, `solution/` and `lab-changes/`. A book whose manuscript prints different lab paths may use `lab_layout: book-defined` in `series/books.yaml`. Each lab folder then needs a `lab.json` with at least `id`, `title` and `required_files`, a `README.md` and `tools/validate_lab_output.py`, and the repository needs `lab-index.json` and a passing `pytest` proof sequence. Book 4 uses this layout.
