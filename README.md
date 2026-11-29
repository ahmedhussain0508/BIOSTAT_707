# BIOSTAT 707 — Checkpoint 1 (PhysioNet/CinC Challenge 2012, set-a)

1. Download dataset-a from https://physionet.org/content/challenge-2012/1.0.0/ and unzip so the repo root contains `data/set-a/<RecordID>.txt` (4000 files) and `data/Outcomes-a.txt`. `data/` is gitignored.
2. From the repo root run `pixi run --locked checkpoint1`. This installs the pinned environment from `pixi.lock` and runs `checkpoint1.ipynb` top to bottom.
3. Files written to `output/`:
   - `set-a_long.csv`
   - `set-a_wide.csv` 
   - `checkpoint1.html` 
   - `checkpoint2.html` 
4. Only `output/checkpoint1.html` and `output/checkpoint2.html` are committed.

*** AI Use Statement is provided at the end of notebook. The majority of code was generated with AI help in step by step rather than hands-off agentic way.


*** Edit (10/08/2026): Although I already provided two AI use statements in the notebook. I would like to provide further transparency. The context provided is the requirements of submission, upload, writing the read.me, and background on the data. Requirements such as long/wide tables and other questions for the project. For some reason, it struggled in providing interesting questions about how to best clean the data and informative missingness (so it took a few iterations to get a good code block). Initially after asking it to generate tables, I noticed the extremes for some variables. I then asked it to go through every variable to suggest which ones are truly impossible. I had the final decision in determining what to keep and what to drop. Then, I requested that it create the corresponding rule set code block.
Please let me know if you have further questions. I am happy to answer and be transparent about the process.

## Checkpoint 3 (set-b and set-c)

1. From the same page, download set-b, set-c, `Outcomes-b.txt` and `Outcomes-c.txt` into `data/`. Extract set-c with `tar -xzf data/set-c.tar.gz -C data` (and set-b the same way if `data/set-b/` is missing).
2. Run `pixi run --locked checkpoint3`. It loads the Checkpoint 2 model from `output/cp2_final_model.joblib` and the Checkpoint 2 out-of-fold predictions from `output/cp2_oof_predictions.csv`, and writes `output/checkpoint3.html`. It takes a few minutes.
3. Committed for Checkpoint 3: `output/checkpoint3.html`, `output/cp2_final_model.joblib` and `output/cp2_oof_predictions.csv`.

The AI use statement is at the top of `checkpoint3.ipynb`.


