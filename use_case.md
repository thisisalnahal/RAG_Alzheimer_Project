# Use Case: Alzheimer's & Memory-Loss Awareness Assistant

## Problem
Reliable information about Alzheimer's disease and memory loss is spread across long documents
(worksheets, scientific guidelines, care guides). Families and students often cannot quickly find
what a trusted source says, and general chatbots may answer with information that is not supported
by trusted sources.

## Intended users
- Family members and caregivers who want general awareness information
- Students learning about Alzheimer's, dementia, and risk reduction

## Main scenario
A user asks a question (for example: "What are the warning signs of Alzheimer's?").
The assistant retrieves the most relevant passages from our PDFs, sends them to a Gemini model,
and returns a short answer together with the **source file and page number**.

## What the assistant does
- Answers only from the selected PDF documents
- Shows the source file name and page (and a text snippet) for each answer
- Says "The information was not found in the reference documents." when the answer is not available

## What the assistant does NOT do (safety limits)
- It does **not diagnose** any person
- It does **not recommend treatment, medications, or doses**
- It is **not** a substitute for a doctor or another qualified health professional
- It does not use outside knowledge to fill gaps

## Knowledge base
4 PDFs in `data/` covering: what Alzheimer's/dementia is, warning signs, risk reduction, and care/support.
Origins are listed in `sources.txt`.
