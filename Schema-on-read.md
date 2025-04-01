Databricks Code Example for Schema on Read (Using Raw JSON in Data Lake)
📌 Scenario: We store raw event logs in an S3 data lake and apply schema only when querying.

Step 1: Load Raw JSON Without Schema
python
Copy
Edit
# Read raw JSON without schema enforcement
df_raw = spark.read.json("s3://raw-data/events/")

df_raw.show(5)
🔍 Result: Since schema is inferred, unexpected fields might appear, leading to inconsistencies.

Step 2: Apply Schema at Query Time
python
Copy
Edit
df_raw.createOrReplaceTempView("events")

# Query with schema application at read time
df_clean = spark.sql("""
    SELECT 
        CAST(event_id AS STRING) AS event_id,
        CAST(user_id AS STRING) AS user_id,
        CAST(event_type AS STRING) AS event_type,
        CAST(event_timestamp AS TIMESTAMP) AS event_timestamp
    FROM events
""")

df_clean.show()
Key Takeaways:
✅ Schema is applied at read time, offering flexibility.
✅ Good for exploratory or unstructured data.
✅ Slower queries due to runtime schema application.