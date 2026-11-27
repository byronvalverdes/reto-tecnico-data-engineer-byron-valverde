# Data Engineering Challenge 

End-to-end solution built in **Google Colab** using **SQLite** and **PySpark**, including full execution outputs inside the notebook.

## Notebook Overview (`reto_sql_pyspark_colab.ipynb`)

### Part 1 — SQL (SQLite)
- **Question 1:** String normalization (accents, special characters, and whitespace) and cross-checking against `Resultados_Qatar`.
- **Question 2:** Top team selection per group and matching against `Clasificados` by standing.
- **Question 3:** Identifying "Elite Teams" using `NTILE(5)` over accumulated points (top quintile).

### Part 2 — PySpark
- **Question 4:** Creating player and country DataFrames, identifying the top-ranked player per country, recalculating rankings by goal efficiency (`goals / matches`), and exporting results.
- **Question 5:** Reading `CENTROS_EDUCATIVOS_MADRID.json`, computing average coordinates (`x_promedio`, `y_promedio`) per `centro_titularidad`, calculating Euclidean distance via a UDF, and selecting the most central school per group.
- **Question 6:** Exporting results to `/tmp` in **Parquet**, **JSON**, and **CSV** (`|` delimiter with header), logging generation messages to console, and providing a technical rationale for using **Parquet** over CSV and JSON for large-scale processing in Databricks.

## How to Run
1. Open the `.ipynb` notebook in **Google Colab**.
2. Upload `CENTROS_EDUCATIVOS_MADRID.json` to `/content` before running the PySpark cells that read it.
3. Run cells sequentially to reproduce DataFrames, schemas, exports, and outputs.