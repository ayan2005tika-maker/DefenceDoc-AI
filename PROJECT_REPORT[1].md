
# DEFENCEDOC AI - PROJECT REPORT

## 1. Introduction
DefenceDoc AI is a prototype designed to assist users in understanding
Indian defence procurement documents.

## 2. Problem Statement
Defence documents contain technical terminology and abbreviations.
Understanding these documents can be difficult for new readers.

## 3. Objectives
- Identify and expand verified defence acronyms.
- Flag unknown uppercase terms for verification.
- Generate extractive summaries of document text.

## 4. Dataset
The Defence Acquisition Procedure (DAP) 2020 PDF was used
for text extraction and acronym analysis.

## 5. Methodology
- PDF text extraction using PyPDF.
- Acronym candidate extraction using regular expressions.
- Frequency analysis using Counter.
- Dictionary-based acronym expansion.
- Frequency-based extractive summarisation.
- Evaluation using accuracy and ROUGE metrics.

## 6. Results
Contextual acronym evaluation achieved 100% accuracy
on 8 handcrafted test cases.

ROUGE-1 F1: 0.2689
ROUGE-2 F1: 0.1188
ROUGE-L F1: 0.1443

## 7. User Interface
A Gradio interface provides acronym expansion
and document summarisation features.

## 8. Limitations
This is a baseline MVP. It does not use a fine-tuned
language model. The evaluation dataset is small,
and summary quality needs further improvement.

## 9. Future Scope
- Larger verified acronym dataset.
- Improved contextual understanding.
- Integration of a small language model.
- Expert-reviewed evaluation.

## 10. Conclusion
DefenceDoc AI demonstrates a basic document assistant
workflow for Indian defence procurement documents.
