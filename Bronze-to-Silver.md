1. Medallion Architecture: Bronze & Silver Layers
The pipeline follows a common data engineering pattern known as the Medallion Architecture, which organizes data into logical layers.

Bronze Layer: This is the initial landing zone for raw data. The data is ingested "as-is" from the source system (a CSV file in this case) with minimal transformation. Its primary purpose is to create a historical archive of the source data.
Silver Layer: This layer contains data that has been cleaned, validated, and enriched. The raw data from the Bronze layer is processed to create a more reliable and queryable dataset.
2. Data Quality & Validation (Bronze to Silver)
A critical step in moving data from Bronze to Silver is enforcing data quality rules. Invalid or duplicate data is filtered out from the main tables and rerouted for inspection.

Duplicate Handling:

Logic: The process identifies duplicate records based on a unique key.
Outcome: Only one unique instance of the record is kept in the main sales and customer tables. The duplicates are moved to a separate duplicates table for auditing.
Data Format Validation:

Logic: The process checks for specific data formats, such as a valid email address.
Outcome: Rows with data that fails validation (e.g., incorrect email format) are considered "bad records." They are removed from the main data flow and moved to an error_records table.
3. Efficient Updates with Change Data Capture (CDC)
Instead of reloading the entire dataset every time the pipeline runs, the process intelligently handles only the changes.

Concept: The pipeline identifies which rows are new or have been updated in the source file.
Implementation: It uses a merge operation to update only the changed records in the target Silver tables. This is significantly more efficient than a full-table rewrite, especially for very large datasets.
Verification: An operation_date column in the target table tracks when each row was last inserted or updated, making it easy to see which specific records were affected during a pipeline run.
4. Tracking History: Slowly Changing Dimensions (SCD) Type 2
To maintain a complete history of changes to important data, the pipeline implements an SCD Type 2 pattern.

Concept: When a record is updated, the old version is not deleted or overwritten. Instead, it is preserved to provide a historical view of the data.
Implementation:
The current version of the record resides in the main Silver table (e.g., sales).
When an update occurs, the previous version of the record is moved to an archive table.
This ensures that you can query the data as it existed at any point in time. For example, you can see both the old and new unit_price for a customer after a change was made.
5. Future State: The Gold Layer & Dimensional Modeling
The final step in the architecture is to prepare the data for business intelligence and analytics.

Concept: The Gold layer contains highly refined, aggregated data organized for reporting.
Implementation Plan:
Create a Star Schema, which is a standard for data warehouses.
Dimension Tables: These tables describe business entities (e.g., Customer, Product, Category, Supplier). They are often copies of the cleaned Silver tables.
Fact Table: A central FactSales table will contain business measurements or "facts" (e.g., quantity, unit_price, total_sales) and foreign keys that link to the dimension tables. This structure is optimized for fast and easy querying.