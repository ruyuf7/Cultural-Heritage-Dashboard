# Digital Heritage Clean Dataset — Data Dictionary

This document describes `Digital_Heritage_Clean.csv`. Each row is identified by a unique `Sample_ID`. The original source file remains unchanged.

| Column | Data type | Description |
| --- | --- | --- |
| `Sample_ID` | Text | Unique identifier for the sample. Stored as text so leading zeros are preserved. |
| `Tradition_Name` | Text | Name of the cultural tradition associated with the sample. |
| `Region` | Text | Chinese province-level region recorded for the sample. This column was named `Country` in the source file. |
| `Duration_s` | Integer | Duration of the sample in seconds. |
| `Duration_Minutes` | Decimal | Duration expressed in minutes, calculated as `Duration_s / 60`. |
| `Participants` | Integer | Number of participants recorded for the sample. The dataset does not state whether the same people may appear in multiple samples. |
| `Language` | Text | Language or language variety recorded for the sample. |
| `Motion_Complexity` | Decimal | Numeric motion-related metric. Its exact calculation, scale interpretation, and preferred direction require source documentation. |
| `Audio_Rhythm` | Decimal | Numeric audio-rhythm metric. Its exact calculation, scale interpretation, and preferred direction require source documentation. |
| `Text_Sentiment` | Decimal | Numeric text-sentiment metric. Its exact model, calculation, and scale interpretation require source documentation. |
| `Authenticity_Score` | Decimal | Numeric authenticity metric. Its definition, calculation method, and preferred direction require source documentation. |
| `SSIM` | Decimal | Technical metric labeled `SSIM` in the source. The dataset does not confirm its calculation or interpretation; source documentation is required. |
| `FID` | Decimal | Technical metric labeled `FID` in the source. The dataset does not confirm its calculation or interpretation; source documentation is required. |
| `Target` | Text | Classification label assigned to the sample. The intended taxonomy and whether this is an observed or predicted label require source documentation. |

## Power BI import notes

- Explicitly set `Sample_ID` to **Text** during import.
- Set `Duration_s` and `Participants` to **Whole number**.
- Set `Duration_Minutes` and all score or metric columns to **Decimal number**.
- Treat `Region`, `Tradition_Name`, `Language`, and `Target` as categorical text fields.
