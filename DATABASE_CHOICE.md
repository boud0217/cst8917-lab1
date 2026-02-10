# Database Choice

## 1. Choice: Azure Cosmos DB (Serverless Mode)

## 2. Justification

Azure Cosmos DB Serverless is the optimal choice for serverless Azure Functions because it aligns perfectly with the pay-per-use model, you only pay for actual requests consumed with no minimum costs. The free tier provides 1000 RU/s and 25GB storage, making it cost-free for development and low-traffic applications. It offers native JSON document storage with flexible schema and powerful SQL-like querying capabilities, which is ideal for storing and retrieving function results. The Python SDK (azure-cosmos) integrates seamlessly with minimal setup complexity, and the database automatically scales to handle burst traffic patterns typical of serverless workloads.

## 3. Alternatives Considered

### Azure Table Storage
- **Rejected because**: While cheaper at very high consistent volumes (~$0.045/GB/month), it lacks a free tier and doesn't align as well with sporadic serverless traffic patterns. Query capabilities are limited to simple key-value lookups, and the entity-based model is less intuitive than Cosmos DB's native JSON documents.

### Azure SQL Database
- **Rejected because**: More complex to set up and manage, designed primarily for relational data rather than JSON documents. Even in serverless mode, it starts at ~$5/month and requires more schema management. JSON support exists but is a secondary feature rather than a core capability.

### Azure Blob Storage
- **Rejected because**: it is not a database. It's object storage without querying capabilities. You'd need to download entire blobs to search data, making it unsuitable for structured, queryable function results. Better suited for file storage and backups.

## 4. Cost Considerations

### Free Tier (Per Azure Subscription)
- 1000 RU/s throughput (always free)
- 25 GB storage (always free)
- Ideal for development, testing, and low-traffic production apps

### Serverless Pricing (After Free Tier)
- **Request Units**: $0.25 per million RU consumed
- **Storage**: $0.25 per GB/month
- **No minimum cost**: Pay only for what you use

### Cost Examples
- **10K requests/month, 1GB data**: $0 (within free tier)
- **100K requests/month, 5GB data**: $0 (within free tier)
- **1M requests/month, 10GB data**: ~$2.75/month (if exceeding free tier)
- **10M requests/month, 50GB data**: ~$15/month

### When Table Storage Becomes Cheaper
Table Storage becomes more cost-effective only at very high, consistent volumes (10M+ requests/month with 100GB+ data), where its flat storage pricing (~$0.045/GB) beats Cosmos DB's per-request model.
