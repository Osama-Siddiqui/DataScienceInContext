# DATA 607 - Data Science in Context: ETL vs. ELT

This presentation compares ETL and ELT using a fictional retail sales dataset and demonstrates how SQL can standardize store names, remove exact duplicates and flag missing values.

To reproduce the demonstration, run the sql commands below. The script creates its own temporary staging table; no manual imports are required. The equivalent input is provided in sample_sales.csv. See the ETL_vs_ELT.pptx. 

/**************STEP 1: create stage table & insert sample data ****************/
DROP TABLE IF EXISTS raw_sales;

CREATE TEMP TABLE raw_sales (
    order_id INT,
    store VARCHAR(50),
    amount NUMERIC(10,2),
    order_date TEXT
);

INSERT INTO raw_sales VALUES
    (101, 'NYC', 250.00, '12/01/2026'),
    (102, 'nyc', 150.00, '2026-12-01'),
    (103, 'Boston', 300.00, '12/02/2026'),
    (103, 'Boston', 300.00, '12/02/2026'),
    (104, 'Chicago', NULL, '12/03/2026');

SELECT * FROM raw_sales;


/**************STEP 2: Create main table and insert transformed data  ****************/
DROP TABLE IF EXISTS clean_sales;

CREATE TEMP TABLE clean_sales AS
SELECT DISTINCT
    order_id,
    UPPER(TRIM(store)) AS store,
    amount,
    CASE
        WHEN order_date LIKE '%/%'
            THEN TO_DATE(order_date, 'MM/DD/YYYY')
        ELSE order_date::DATE
    END AS order_date
FROM raw_sales
WHERE amount IS NOT NULL;

SELECT * FROM clean_sales
ORDER BY order_id;

/**************STEP 3: Check for corrupt/missing data ****************/
 SELECT *,   'Missing sales amount' AS issue
FROM raw_sales
WHERE amount IS NULL;

/**************STEP 4: Inspect data ****************/
SELECT
    store,
    COUNT(*) AS total_orders,
    SUM(amount) AS total_sales
FROM clean_sales
GROUP BY store
ORDER BY total_sales DESC;
