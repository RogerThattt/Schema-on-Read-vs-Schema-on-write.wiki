Databricks Code Example for Schema on Write (Using Delta Lake)
📌 Scenario: We receive daily customer transactions in JSON format. The schema is enforced before storing in Delta Lake.

Step 1: Define Schema
python
Copy
Edit
from pyspark.sql.types import StructType, StructField, StringType, IntegerType, DoubleType

# Define strict schema
transaction_schema = StructType([
    StructField("transaction_id", StringType(), False),
    StructField("customer_id", StringType(), False),
    StructField("amount", DoubleType(), False),
    StructField("transaction_date", StringType(), False)  # Could be timestamp
])
Step 2: Read JSON with Schema and Write to Delta
python
Copy
Edit
# Read raw JSON with enforced schema
df = spark.read.schema(transaction_schema).json("s3://raw-data/transactions/")

# Write to Delta Lake (Schema enforced)
df.write.format("delta").mode("overwrite").save("s3://processed-data/delta/transactions")
Step 3: Query the Structured Data
python
Copy
Edit
# Load Delta Table with schema enforced
df_delta = spark.read.format("delta").load("s3://processed-data/delta/transactions")

df_delta.createOrReplaceTempView("transactions")

# Query structured data
spark.sql("SELECT customer_id, SUM(amount) FROM transactions GROUP BY customer_id").show()
Key Takeaways:
✅ Schema is enforced before writing to Delta Lake.
✅ Queries run faster since data is pre-validated.
✅ Great for transactional & structured use cases.

