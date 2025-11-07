Physician Notetaker AI System
Overview
This project implements an AI-powered pipeline for medical transcription, NLP-based summarization, sentiment analysis, and SOAP note generation from physician-patient conversations. The goal is to extract key medical information, analyze patient sentiment and intent, and create structured clinical documentation automatically.

Features
Medical NLP Summarization
Named Entity Recognition (NER) to extract Symptoms, Treatment, Diagnosis, Prognosis using biomedical transformer models.
Text Summarization to convert transcripts into concise medical reports.
Keyword Extraction to highlight important medical phrases via TF-IDF.
Sentiment & Intent Analysis
Uses transformer-based sentiment classifiers to categorize patient sentiment as Anxious, Neutral, or Reassured.
Detects patient intent like “Seeking reassurance” or “Reporting symptoms”.
SOAP Note Generation
Automated generation of structured SOAP notes (Subjective, Objective, Assessment, Plan) based on extracted entities and conversation summaries.
Logical mapping of transcript segments to clinical documentation sections.
Interactive User Input
Final UI step for users to input transcript text.
Sequential execution of NLP tasks on the provided input.
Outputs all analysis components and SOAP note interactively in Google Colab.



Usage Instructions
Upload the provided .py file or copy the notebook cells to Google Colab.
Install dependencies with pip (transformers, scikit-learn, ipywidgets).
Load models and initialize the pipeline.
Enter or paste the medical transcript into the UI text box at the end.
Click “Analyze Transcript” to view extraction, summarization, sentiment, keywords, and SOAP notes.
Adjust model parameters like summary length as needed for different transcript sizes.

