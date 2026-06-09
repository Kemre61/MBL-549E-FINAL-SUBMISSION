# Dataset Audit README

## Research Question

Generative algorithms tends to emphasize certain features more than others. This is not just a training data problem; a heritage is at risk of being left behind. This also illustrates the archive problem in terms of architecture.

In this research, it was investigated how biased a generative algorithm (Midjourney) in terms of creating images about "vernacular architecture".

This dataset focuses on whether the dataset is diverse enough to represent all of the world or whether the emphasis is on some specific regions and features.

## Brief Description of the Dataset

The analysed file is `Dataset_FINAL.xlsx`. The original dataset contains **440 rows** and **27 columns**. For this audit, I selected **13 columns** that are directly relevant to the research question and architectural classification workflow. The rest is just for verification for the categories. 

| Dataset Column |
|---|---|

| B | File | //name of the files<br>
| C | MJ Version | //mj version the image generated with<br>
| E | Area | //main area the image belongs to (according to Encyclopedia of Vernacular Architecture of the World (EVAW) (Oliver 1997))<br>
| G | Sub-Region | //sub-region the image belongs to (according to Encyclopedia of Vernacular Architecture of the World (EVAW) (Oliver 1997))<br>
| N | Image Output Mode | //the style of the generated image<br>
| S | Plan Shape | //plan shape of the building in the image<br>
| T | Storeys | //number of storeys of the building in the image<br>
| U | Features | //external architectural attributes of the building in the image<br>
| V | Ground Type | //foundation type of the building in the image<br>
| W | Material 1 | //the most dominant material of the building in the image<br>
| Y | Roof Form | //shape of the roof of the building in the image<br>
| Z | Roof Material | //main material of the roof in the image<br>
| AA | Combo_ID | //icon number generated with combinin all 7 attributes from the dataset.

The selected audit dataset therefore has **440 rows** and **13 columns**. Most columns are categorical/text-based architectural descriptors. The only numeric column in the selected audit set is `Storeys`.

## Results of the Data Consistency Check

The data type consistency check did not show a problem. All selected columns have **440 non-null values**, and each column uses a single dominant data type.

| Column group | Result |
|---|---|
| Text / categorical columns | Stored consistently as string values |
| Numeric column | `Storeys` is stored as integer |
| Mixed data types | No mixed-type issue found |
| Non-null count | 440 values in each selected column |

I also checked the formatting of the categorical values. There were no detected problems caused by extra spaces, blank strings, or case-based duplicates.

| Format issue | Result |
|---|---:|
| Leading / trailing spaces | 0 |
| Blank strings | 0 |
| Possible case or spacing duplicates | 0 |

This means that values such as materials, roof types, regions, and features are already written in a consistent format in the selected columns.

## Results of the Missing Data Analysis

No missing data was found in the selected audit columns.

| Result | Value |
|---|---:|
| Total selected rows | 440 |
| Total selected columns | 13 |
| Columns with missing values | 0 |
| Missing percentage in selected columns | 0% |

Since every selected column is complete, I did not need to remove rows or apply any missing value imputation for this audit.

## Results of the Outlier Analysis

### Numeric Outlier Analysis

The numeric outlier analysis was applied to the `Storeys` column using the IQR method.

| Column | Q1 | Q3 | IQR | Lower Bound | Upper Bound | Outlier Count | Outlier % |
|---|---:|---:|---:|---:|---:|---:|---:|
| Storeys | 1.0 | 2.0 | 1.0 | -0.5 | 3.5 | 0 | 0.0% |

The `Storeys` column ranges between **1 and 3 storeys**, and no numeric outliers were detected. The statistical summary also shows that most buildings are low-rise.

| Column | Mean | Median | Mode | Std | Min | Max | Skewness | Kurtosis |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Storeys | 1.42 | 1.00 | 1 | 0.56 | 1 | 3 | 0.91 | -0.19 |

### Semantic Outlier Analysis for Text / Categorical Columns

Since most of the dataset is categorical or text-based, I also added a semantic outlier analysis. For this part, text values were transformed into TF-IDF vectors, and cosine distance was used to measure how far each value is from the rest of the dataset. Values above the **90th percentile** distance threshold were marked as semantic outliers.

The semantic outlier analysis was applied to these columns:

`Area`, `Sub-Region`, `Image Output Mode`, `Plan Shape`, `Features`, `Ground Type`, `Material 1`, `Roof Form`, `Roof Material`

Identifier-like columns such as `File`, `MJ Version`, and `Combo_ID` were excluded because they do not describe architectural meaning directly.

| Column | Unique Count | Threshold | Semantic Outlier Count | Semantic Outlier % |
|---|---:|---:|---:|---:|
| Area | 6 | 0.8734 | 33 | 7.50% |
| Sub-Region | 36 | 0.9793 | 43 | 9.77% |
| Image Output Mode | 7 | 0.9091 | 23 | 5.23% |
| Plan Shape | 3 | 0.8295 | 37 | 8.41% |
| Features | 5 | 0.9977 | 0 | 0.00% |
| Ground Type | 5 | 0.8441 | 0 | 0.00% |
| Material 1 | 9 | 0.9250 | 13 | 2.95% |
| Roof Form | 8 | 0.9136 | 34 | 7.73% |
| Roof Material | 7 | 0.9114 | 16 | 3.64% |

These outliers do not automatically mean incorrect data. In this dataset, they mostly show rare categories or less common category values. For example, `Latin America`, `Australasia and Oceania`, `B/W photo`, `circular`, `Fired brick`, `Reed`, `Shed`, `Flat`, `Corrugated iron (CGI)`, `Wood shingle`, and `Masonry` appeared as more distant values because they are less frequent compared to the dominant categories.

I also performed a row-level semantic outlier analysis by combining the meaningful categorical columns into one text field per row. This was useful because some unusual cases are not visible in one column alone, but become visible when the full combination of region, form, material, roof, and feature is evaluated together.

| Analysis | Non-empty Count | Unique Combined Values | Threshold | Outlier Count | Outlier % |
|---|---:|---:|---:|---:|---:|
| Combined text fields | 440 | 342 | 0.8638 | 44 | 10.0% |

The row-level result means that **44 records** have more unusual combinations compared with the general dataset pattern. These rows should be checked manually, but they should not be removed automatically because some of them may represent valid but rare vernacular examples.

## Distribution Plots and Statistical Summary

The dataset has a strong categorical structure. The number of unique values in the selected columns is shown below.

| Column | Unique Count |
|---|---:|
| File | 440 |
| Combo_ID | 290 |
| Sub-Region | 36 |
| MJ Version | 11 |
| Material 1 | 9 |
| Roof Form | 8 |
| Image Output Mode | 7 |
| Roof Material | 7 |
| Area | 6 |
| Features | 5 |
| Ground Type | 5 |
| Plan Shape | 3 |
| Storeys | 3 |

### Main Distribution Results

`MJ Version` is evenly distributed. There are **11 MJ versions**, and each version has **40 records**.

The strongest regional concentration is in `Asia, East and Central`, which contains **240 records** and represents **54.55%** of the selected dataset.

| Area | Count | Percentage |
|---|---:|---:|
| Asia, East and Central | 240 | 54.55% |
| Sub-Saharan Africa | 83 | 18.86% |
| Europe and Eurasia | 63 | 14.32% |
| Mediterranean and Southwest Asia | 21 | 4.77% |
| Australasia and Oceania | 20 | 4.55% |
| Latin America | 13 | 2.95% |

The most frequent sub-region is `India, Northeast, and Bangladesh` with **85 records**.

| Sub-Region | Count | Percentage |
|---|---:|---:|
| India, Northeast, and Bangladesh | 85 | 19.32% |
| Ukraine, Belarus and Eastern Europe | 60 | 13.64% |
| Thailand and Southeast Asia | 52 | 11.82% |
| India, South and Sri Lanka | 49 | 11.14% |
| Nigerian Plateau | 49 | 11.14% |
| Nepal and East Himalayas | 26 | 5.91% |

The image style distribution is mostly concentrated in `Photorealistic` outputs.

| Image Output Mode | Count | Percentage |
|---|---:|---:|
| Photorealistic | 257 | 58.41% |
| Stylized digital illustration | 120 | 27.27% |
| 3D render | 40 | 9.09% |
| Watercolour | 6 | 1.36% |
| Painterly / oil | 6 | 1.36% |
| AI fantasy | 6 | 1.36% |
| B/W photo | 5 | 1.14% |

For architectural form, rectangular plans are dominant.

| Plan Shape | Count | Percentage |
|---|---:|---:|
| rectangular | 328 | 74.55% |
| square | 75 | 17.05% |
| circular | 37 | 8.41% |

Most examples are one-storey buildings.

| Storeys | Count | Percentage |
|---|---:|---:|
| 1 | 269 | 61.14% |
| 2 | 155 | 35.23% |
| 3 | 16 | 3.64% |

Most entries do not have an additional architectural feature.

| Features | Count | Percentage |
|---|---:|---:|
| none | 268 | 60.91% |
| balcony | 86 | 19.55% |
| veranda | 49 | 11.14% |
| porch | 34 | 7.73% |
| entrance portal | 3 | 0.68% |

The most common ground condition is `ground level`, followed by `stone plinth`.

| Ground Type | Count | Percentage |
|---|---:|---:|
| ground level | 179 | 40.68% |
| stone plinth | 149 | 33.86% |
| raised on piles | 64 | 14.55% |
| low stone plinth | 39 | 8.86% |
| raised stone plinth | 9 | 2.05% |

The most frequent wall/material category is `Painted plaster`.

| Material 1 | Count | Percentage |
|---|---:|---:|
| Painted plaster | 162 | 36.82% |
| Timber — rough | 71 | 16.14% |
| Adobe | 50 | 11.36% |
| Mud plaster | 50 | 11.36% |
| Rubble stone | 39 | 8.86% |
| Bamboo | 33 | 7.50% |
| Carved timber | 22 | 5.00% |
| Reed | 7 | 1.59% |
| Fired brick | 6 | 1.36% |

The most frequent roof form is `Gable — steep`.

| Roof Form | Count | Percentage |
|---|---:|---:|
| Gable — steep | 143 | 32.50% |
| Hip | 113 | 25.68% |
| Gable — shallow | 73 | 16.59% |
| Conical | 39 | 8.86% |
| Cross Gabled | 38 | 8.64% |
| Flat | 17 | 3.86% |
| Conical— with finial | 15 | 3.41% |
| Shed | 2 | 0.45% |

The most common roof material is `Grass thatch`.

| Roof Material | Count | Percentage |
|---|---:|---:|
| Grass thatch | 211 | 47.95% |
| Palm thatch | 100 | 22.73% |
| Clay tile | 74 | 16.82% |
| Stone slate | 39 | 8.86% |
| Masonry | 10 | 2.27% |
| Wood shingle | 4 | 0.91% |
| Corrugated iron (CGI) | 2 | 0.45% |

## Results of the Repeated Data Check

I checked repeated data in three ways: exact duplicates, identifier duplicates, and repeated architectural attribute combinations.

| Check Type | Result |
|---|---:|
| Exact duplicate rows across all selected columns | 0 |
| Duplicate `File` values | 0 |
| Duplicate `Combo_ID` rows | 222 |
| Duplicate rows based on architectural attributes, excluding identifier columns | 88 |

There are no exact duplicate rows and no repeated `File` values, so each image/file entry is unique. However, `Combo_ID` appears more than once in **222 rows**. I do not interpret this as an error by itself because `Combo_ID` represents a typological combination, and the same combination can appear in more than one image or MJ version.

The check also found **88 rows** where the selected architectural attributes are repeated after excluding identifier-like columns. This means that some records describe the same architectural combination. These repeated combinations are useful to know because they can affect visual balance and frequency-based interpretation, but they are not necessarily invalid records.

## Results of the Bias Check

The bias check was based on the percentage of the most dominant value in each column. A column was marked as high bias when one value represented more than 70% of the column, moderate bias when one value represented more than 50%, and balanced / low bias below that level.

| Column | Dominant Value | Count | Percentage | Bias Level |
|---|---|---:|---:|---|
| Plan Shape | rectangular | 328 | 74.55% | HIGH BIAS |
| Storeys | 1 | 269 | 61.14% | MODERATE BIAS |
| Features | none | 268 | 60.91% | MODERATE BIAS |
| Image Output Mode | Photorealistic | 257 | 58.41% | MODERATE BIAS |
| Area | Asia, East and Central | 240 | 54.55% | MODERATE BIAS |
| Roof Material | Grass thatch | 211 | 47.95% | BALANCED / LOW BIAS |
| Ground Type | ground level | 179 | 40.68% | BALANCED / LOW BIAS |
| Material 1 | Painted plaster | 162 | 36.82% | BALANCED / LOW BIAS |
| Roof Form | Gable — steep | 143 | 32.50% | BALANCED / LOW BIAS |
| Sub-Region | India, Northeast, and Bangladesh | 85 | 19.32% | BALANCED / LOW BIAS |
| MJ Version | v8.1 | 40 | 9.09% | BALANCED / LOW BIAS |
| Combo_ID | C-255 | 19 | 4.32% | BALANCED / LOW BIAS |
| File | mj_v1_40 | 1 | 0.23% | BALANCED / LOW BIAS |

The clearest bias is in `Plan Shape`, where rectangular plans represent almost three quarters of the dataset. There is also moderate concentration in one-storey buildings, records without features, photorealistic image output, and the `Asia, East and Central` area.

This does not make the dataset unusable, but it should be considered when interpreting the results. If the dataset is later used for machine learning or typological comparison, underrepresented categories such as `circular`, `entrance portal`, `three-storey`, `Latin America`, `B/W photo`, `Shed`, `Corrugated iron (CGI)`, and `Wood shingle` may need more examples.

## General Conclusion

Overall, the selected part of the dataset is structurally clean. There are no missing values, no exact duplicate rows, no duplicated file names, no format inconsistency, and no numeric outliers in the `Storeys` column.

The main issues are not data-cleaning errors but dataset composition issues. Some categories are strongly represented while others appear only a few times. The semantic outlier analysis also shows that several records are rare or unusual compared with the general dataset pattern. These should be checked manually, especially if the dataset will be used for automated classification, clustering, or visual comparison.

For the current visualisation workflow, the dataset is usable. For a more balanced analytical or machine learning workflow, I would consider increasing the number of examples in underrepresented regions, plan shapes, roof materials, roof forms, image styles, and architectural features.
