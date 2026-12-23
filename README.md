# JusticeVerse AI — Legal Research and Judgment Recommendation

A team project exploring AI-assisted legal research, case analytics and precedent recommendation.

## Overview

JusticeVerse AI combines hybrid document retrieval with a retrieval-augmented generation (RAG) assistant to support legal research workflows.

## Key components

- **Hybrid retrieval:** Combines semantic similarity from Pinecone with keyword scoring and metadata filtering using Elasticsearch.
- **RAG assistant:** Uses LangChain to generate answers grounded in retrieved legal documents.
- **Three workflows:** Legal research assistant, case analytics and precedent recommendation.
- **API layer:** Asynchronous REST endpoints built with FastAPI.
- **Deployment:** Services containerized with Docker.

## Technology stack

Python · FastAPI · LangChain · Pinecone · Elasticsearch · Docker

## Project details

- Team size: 3
- Dataset described in the project: 60 legal case records.
- The project report describes an evaluation plan using Precision@K, Recall@K, MRR and nDCG.
- The resume records a reported 98% accuracy result; the evaluation definition and methodology should be reviewed in the accompanying research material before interpreting this figure.

## Project material

- [Abstract submission](JusticeVerse_Abstract_Submission.docx)
- [Project review presentation](JusticeVerse_Project_Review-1.pptx)
- [Research paper](Team_21_JusticeVerse_AI_Research_paper_Updated.pdf)

## Note

This repository currently contains project documentation and research material. Add the application source code, setup instructions and screenshots here when ready.

## Project Components & Resources

The complete project components and supporting files are available in the shared Google Drive folder:

[**Open JusticeVerse AI Components (Google Drive)**](https://drive.google.com/drive/folders/15BnL2wnv0Hl8M8wa94MxQwovpRRq4Gqk?usp=sharing)

This folder currently contains the project bundle `JusticeVerse Test (2).zip`. Open the folder to access the shared materials.
