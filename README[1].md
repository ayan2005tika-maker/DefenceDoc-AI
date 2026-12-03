
# DefenceDoc AI

An AI-assisted Indian Defence Document Assistant.

## Features
1. Defence acronym expansion using a verified dictionary.
2. Unknown acronym identification for manual verification.
3. Extractive document summarisation.
4. Gradio-based interactive web interface.

## Technologies
- Python
- Pandas
- Regular Expressions
- PyPDF
- Gradio
- ROUGE Score

## Dataset
Defence Acquisition Procedure (DAP) 2020 PDF.

## Evaluation
- Acronym evaluation: 8 handcrafted test cases.
- Contextual acronym accuracy: 100% on this small test set.
- Summary evaluation: ROUGE-1, ROUGE-2 and ROUGE-L.

## Limitations
- Acronym dictionary contains a limited number of verified entries.
- Acronym expansion may require human verification.
- Summarisation uses a frequency-based extractive baseline.
- ROUGE results use a manually written reference summary.
- This is an MVP, not a fine-tuned language model.

## Future Improvements
- Expand the verified acronym dictionary.
- Improve contextual acronym detection.
- Integrate a small language model.
- Improve summary quality with expert evaluation.

## Run
Install dependencies:

pip install pandas pypdf transformers sentencepiece rouge-score gradio
