# Student Performance Prediction — Streamlit Prototype

An educational prototype that loads a bundled scikit-learn-compatible classifier and accepts exam grades, attendance and project submission status. Streamlit displays the predicted class and model score; SQLite stores prediction history locally.

## Run locally
```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Only load the trusted bundled `model.pkl`; pickle files can execute code. The original training dataset, training script, exact library versions and validation metrics are not available in this repository. Therefore the model cannot currently be reproduced or independently evaluated. Scores are not calibrated probabilities. Do not use for admissions, grading, or other decisions about real students. Final exam scores are inputs, so this is not an early-warning model. Keep the application local; the history is shared by users of the same instance.

## Next steps
Recover original training data and code; document feature timing and provenance; add held-out evaluation and privacy controls. No substitute synthetic experiment is presented as the original model.

Author: Salih Bağcı.
