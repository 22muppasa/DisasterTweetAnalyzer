# Model and evaluation notes

**Task** · Binary classification of short reports for a simulated review queue.

**Paths** · The documented learning approach is TF-IDF with logistic regression. The service loads a vectorizer and classifier from local pickle files. Without those files, it can fall back to keyword matches. The API reports the method per prediction.

**Evaluation** · The older F1 figure lacks a reproducible split, class balance, averaging convention and leakage audit. Treat it as unverified. Dashboard confidence and priority numbers do not measure accuracy.

**Reproduction plan** · Establish data provenance and redistribution rights, deduplicate related posts before splitting, fit the vectorizer on training text only, and compare against the keyword rule on the same untouched holdout. Report the split, label counts, confusion matrix, positive-class precision, recall and F1.

**Failure modes** · Figurative language can trigger a keyword match. A report can omit a location, describe an old event or repeat an unverified claim. Human verification is essential.

**Artifact handling** · Pickle loading can execute code. Use only artifacts you independently trust. The [simulation walkthrough](README.md#add-the-simulation-api) avoids loading the bundled files. No redistribution rights for the existing dataset or artifacts are asserted here.
