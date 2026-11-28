# Digital Cultural Heritage Analytics

A Power BI dashboard exploring cultural diversity, preservation metrics, and digital heritage quality across Chinese traditions and regions.

![Dashboard](images/dashboard.png)

## Key metrics

| Metric | Value |
|---|---|
| Total samples | 2K |
| Traditions | 10 |
| Regions | 10 |
| Average duration | 3.49 minutes |
| Average authenticity score | 92.05% |

## Dashboard contents

- **Filters:** Region, Tradition, Language, Heritage Category
- **Samples by Tradition:** Shadow Puppetry leads with 231 samples, followed by Guqin Performance (212) and Calligraphy (209)
- **Heritage Category Distribution:** close to even across Ritual (21.1%), Oral Tradition (20.5%), Music (20.1%), Dance (19.7%) and Performance (18.7%)
- **Samples by Region:** Tibet has the most samples (221), then Guangdong and Shanxi (211 each)
- **Average Authenticity by Tradition:** all traditions score about 92%, with Dragon Dance highest at 92.63%

## Data source

- **Source:** Kaggle, `Chinese_Cultural_Preservation_Dataset.csv`
- **Size:** 2,000 rows × 13 columns, one row per cultural sample
- **Quality check:** no missing values, no duplicate rows, no duplicate `Sample_ID`s

> Note: the data appears to be synthetic (near-even counts per category and region, and some tradition/category pairings that don't match reality), so the dashboard demonstrates analysis and design skills rather than real-world findings.

## Data operations

### 1. Data cleaning (`Chinese_Cultural_Preservation_Dataset.csv` → `Digital_Heritage_Clean.csv`)

| Operation | Details |
|---|---|
| Renamed column | `Country` → `Region`, since the values are Chinese province-level regions (Tibet, Beijing, Yunnan…) |
| Added calculated column | `Duration_Minutes` = `Duration_s / 60`, rounded to 1 decimal |
| Preserved IDs as text | `Sample_ID` stored as text so leading zeros (`0001`) are kept |
| Raw file kept unchanged | All other values are identical to the source file |

### 2. Power Query (M) steps in Power BI

```m
let
    Source = Csv.Document(File.Contents("Digital_Heritage_Clean.csv"),
        [Delimiter=",", Columns=14, Encoding=65001, QuoteStyle=QuoteStyle.Csv]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers", {
        {"Sample_ID", type text}, {"Tradition_Name", type text}, {"Region", type text},
        {"Duration_s", Int64.Type}, {"Duration_Minutes", type number}, {"Participants", Int64.Type},
        {"Language", type text}, {"Motion_Complexity", type number}, {"Audio_Rhythm", type number},
        {"Text_Sentiment", type number}, {"Authenticity_Score", type number},
        {"SSIM", type number}, {"FID", type number}, {"Target", type text}}, "en-US")
in
    #"Changed Type"
```

1. **Load CSV** with UTF-8 encoding
2. **Promote headers**: the first row becomes column names
3. **Set data types**: text for IDs and categories, whole numbers for `Duration_s` and `Participants`, decimals for all scores and metrics

### 3. DAX measures

| Measure | DAX | Format |
|---|---|---|
| Total Samples | `DISTINCTCOUNT('Digital Heritage'[Sample_ID])` | `#,0` |
| Total Traditions | `DISTINCTCOUNT('Digital Heritage'[Tradition_Name])` | `#,0` |
| Total Regions | `DISTINCTCOUNT('Digital Heritage'[Region])` | `#,0` |
| Average Duration (Minutes) | `AVERAGE('Digital Heritage'[Duration_Minutes])` | `0.00` |
| Average Authenticity Score | `AVERAGE('Digital Heritage'[Authenticity_Score])` | `0.00%` |

### 4. Visuals and the fields they use

| Visual | Type | Fields |
|---|---|---|
| Filters | Slicers | `Region`, `Tradition_Name`, `Language`, `Target` (Heritage Category) |
| KPI cards | Card | All five measures above |
| Samples by Tradition | Clustered bar chart | `Tradition_Name` × Total Samples |
| Heritage Category Distribution | Donut chart | `Target` × Total Samples |
| Samples by Region | Clustered bar chart | `Region` × Total Samples |
| Average Authenticity by Tradition | Clustered bar chart | `Tradition_Name` × Average Authenticity Score |

## Tools

- Power BI Desktop (Power Query, DAX)

## Files

```
├── Chinese_Cultural_Preservation_Dataset.csv          # Raw dataset from Kaggle (unchanged)
├── Digital_Heritage_Clean.csv                         # Cleaned dataset used by the dashboard
├── DATA_DICTIONARY.md                                 # Column descriptions and data types
├── Digital_Cultural_Heritage_Analytics.pbip           # Power BI project, open this in Power BI Desktop
├── Digital_Cultural_Heritage_Analytics.Report/        # Report layout, visuals and theme
├── Digital_Cultural_Heritage_Analytics.SemanticModel/ # Data model, Power Query and DAX measures
├── Digital_Cultural_Heritage_Analytics.pdf            # PDF export of the dashboard
└── images/dashboard.png                               # Dashboard screenshot
```

## How to open the dashboard

1. Clone or download this repository.
2. Open `Digital_Cultural_Heritage_Analytics.pbip` in Power BI Desktop. If the project format is turned off, enable it under *File → Options → Preview features → Power BI Project (.pbip) save option*.
3. The data source points to a local path. Go to *Transform data → Data source settings → Change Source* and select `Digital_Heritage_Clean.csv` from where you saved the repository.
4. Click **Refresh**.
