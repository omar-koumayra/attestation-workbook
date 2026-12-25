# Attestation workbook

![Illustration: cases colored by age, a barcode label and daily reports](workbook.png)

*An illustration with sample data, not a screenshot of the real file.*

An Excel VBA workbook I built and maintain for the daily document attestation work in a visa office. It's used every working day on two computers.

This page describes the project. The file itself belongs to my workplace, so there is no company code or data here.

## What it does

- **Daily reports:** generates three reports in a fixed layout and emails reports through Outlook
- **Labels:** prints barcode and customer labels from the case data
- **Pending cases:** shows how old each case is in working days, with green, yellow and red alerts
- **Receipts:** creates forms in English and Arabic
- **Autosave:** saves every two minutes

## How it fits together

```mermaid
flowchart LR
  C[Case data] --> R[Three daily reports]
  R --> O[Email through Outlook]
  C --> L[Barcode and<br>customer labels]
  C --> P[Pending cases,<br>colored by age]
  C --> F[Receipts in English<br>and Arabic]
```

## Built with

Excel VBA, Outlook
