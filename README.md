# H&M Customer Segmentation

**From style loyalty to colour exploration**  
Gerasimos Chatzopoulos | Advanced Customer Analytics | Athens University of Economics and Business (AUEB)

## Business objective

> I want customers who keep rebuying a style to buy another colour of that style.

This individual academic project identifies useful groups of repeat-style customers and examines how H&M could encourage them to try another colour of a familiar style. The analysis follows the ten steps in the course segmentation guide, compares alternative decisions and evaluates later purchases using a 92-day holdout period.

## Data and method

The project uses the [H&M Personalized Fashion Recommendations dataset](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations/data): 31,788,324 transaction rows, customer information and article information. The unit of segmentation is the customer; `product_code` serves as a proxy for style. Repeat purchases are defined using at least two distinct purchase dates. A new colour is one not previously observed for that customer and style in the available history.

The final historical cohort contains 411,689 eligible customers. The model was selected using historical data before 23 June 2020; later purchases from 23 June to 22 September 2020 were used for evaluation. Earlier full-period feasibility exploration and later post-holdout comparisons are disclosed in the report.

| Step | Focus |
|---|---|
| 1 | Define the business objective and research questions |
| 2 | Understand the data and explore definitions |
| 3 | Clean the data and establish historical eligibility |
| 4 | Choose relevant features and develop colour-exploration measures |
| 5 | Compare transformations and scaling |
| 6 | Compare clustering methods |
| 7 | List and evaluate alternative solutions |
| 8 | Check size, stability and usefulness; justify the final model |
| 9 | Profile and interpret the customer groups |
| 10 | Evaluate later purchases, compare targeting rules and design a campaign test |

An additional critical review compares opportunity-based and RFM-plus-colour segmentation. These comparisons are exploratory because the holdout had already been examined.

## Main findings

- Only 6.94% of eligible customers repurchased an eligible style during the holdout, but 50.81% of those repurchasers selected a new colour. In total, 14,508 customers (3.52%) converted naturally.
- The selected model is K-means with three clusters, 50 initializations, Min-Max scaling, style loyalty share, context-adjusted colour exploration and log-transformed median repurchase gap.
- The final solution has silhouette 0.316, smallest group share 27.2% and weakest mean group Jaccard 0.973 under 100 reduced-size bootstrap refits (18,000 sampled customers per repetition). Higher silhouettes did not automatically produce more useful customer groups.
- Long-cycle explorers have the highest overall natural conversion (4.51%). Rapid explorers have the highest conversion among eligible-style repurchasers (54.58%). Short-cycle low-colour explorers convert at 1.81% overall but 50.64% conditional on repurchase.
- Opportunity-based and RFM-plus-colour alternatives also produce stable groups. They do not establish that the original segmentation is uniquely optimal. Simple historical and recency rules remain competitive for ranking contacts by natural purchase likelihood.

**Recommendation:** Test reactivation and relevant alternative-colour recommendations in a randomized pilot for the Short-cycle group, while using different messages for the other groups. The dataset does not establish campaign uplift, current inventory, contact permission or true campaign profitability.

## Files

| File | Purpose |
|---|---|
| [HM_Final_Research_Notebook.ipynb](HM_Final_Research_Notebook.ipynb) | Complete Python analysis with saved outputs, decisions and additional experiments |
| [HM_Research_Report_Clear.pdf](HM_Research_Report_Clear.pdf) | Main academic report, organized around the ten steps |
| [HM_Final_Interactive_Report_Updated.html](HM_Final_Interactive_Report_Updated.html) | Interactive report; download and open locally in a web browser |
| [report_source/](report_source/) | R Markdown source and figures for reproducing the academic report |
| [requirements.txt](requirements.txt) | Python dependencies for the Colab analysis |

## Reproduction

### Python analysis (Google Colab)

1. Download `articles.csv`, `customers.csv` and `transactions_train.csv` from the linked Kaggle dataset, subject to its access conditions. CSV files or ZIP archives containing the original CSV filenames are accepted by the notebook.
2. Put the three inputs in one Google Drive folder named `HM_data` or `HM`, directly under `MyDrive`.
3. Open `HM_Final_Research_Notebook.ipynb` in Google Colab. If dependencies are missing, install the packages listed in `requirements.txt` in the Colab runtime.
4. Execute the notebook in order from the first setup cell to rebuild the analysis. It mounts Google Drive and writes reusable checkpoints under `checkpoints_v1` in the data folder. For an existing set of matching checkpoints, follow the resume instructions in the notebook instead. The raw data and checkpoints are intentionally excluded from this repository.

The saved notebook already contains the completed outputs. A full rerun is computationally demanding and requires sufficient Drive and Colab storage. Package versions are not pinned to the original Colab environment; minor numerical or compatibility differences may arise. The original model and its conclusions were frozen before the temporal evaluation.

### Academic report (RStudio)

Open `report_source/HM_Research_Report.Rmd` with its accompanying `figures/` folder in place. Use Knit to PDF or Knit to HTML. The report uses saved results and figures; it does not rerun the analysis or require the original data. Rendering requires R, `rmarkdown`, `knitr`, Pandoc and, for PDF, a working LaTeX distribution. The supplied PDF is ready to read without any software setup beyond a PDF viewer.

## References and scope

- [Course segmentation guide](https://eclass.aueb.gr/modules/document/file.php/INF423/segmentation_manual.html) (AUEB eClass; access may require authentication).
- [H&M Personalized Fashion Recommendations](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations/data), Kaggle.

This is an academic research project, not an official H&M campaign. The original dataset is not redistributed here. The reported future purchases are observational results and should not be interpreted as causal effects of marketing.
