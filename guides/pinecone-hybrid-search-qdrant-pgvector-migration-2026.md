---
title: "Pinecone Hybrid Search 2026: Switch to Qdrant or pgvector"
description: "Pinecone bills merged hybrid searches as 2 read units as of Dec 2026. Compare real Qdrant and pgvector costs with Docker Compose migration steps."
tags: ["pinecone", "qdrant", "pgvector", "migration"]
canonical_url: "https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/pinecone-hybrid-search-qdrant-pgvector-migration-2026.md"
published: true
---

*Disclosure: This technical migration guide uses AI-assisted primary-source research verified against official vendor pricing pages in December 2026. It contains an affiliate link to Make (marked clearly below), which may earn a commission at no extra cost to you.*

# Pinecone Hybrid Search 2026: Switch to Qdrant or pgvector

## Quick Answer: Why did Pinecone hybrid search costs double in December 2026?

Verified: December 2026. Pinecone clarified on its pricing page (detected by [PricingSaaS Pulse](https://pricingsaas.com/news/article/pinecone-clarified-how-hybrid-search-counts-read-units) on December 29, 2026) that merging two hybrid search rankings (keyword plus vector) counts as **2 read units** per query even inside a single request. On Standard ($16 to $18 per million read units), 1 million merged queries on a 2 GB namespace cost $64 to $72/month instead of $32 to $36/month.

Teams running high-QPS retrieval-augmented generation (RAG) workloads should check whether their queries only filter by text (still 1 read request) or fuse two rankings via `score_by` clauses (billed twice). For predictable flat-cost hybrid search, self-hosted Qdrant or Postgres with `pgvector` eliminates per-read-unit multipliers.

## How does Pinecone bill hybrid search, storage, and egress in 2026?

Verified: December 2026. Per [Pinecone official pricing](https://www.pinecone.io/pricing/) and [Understand Pinecone cost](https://docs.pinecone.io/guides/cost/understand-cost), Pinecone meters both vector and document indexes across four dimensions: storage, read units (RU), write units (WU), and egress. Each query uses 1 RU per GB of namespace size (0.25 RU minimum), and server-side fusion saves round trips, not read units.

Here is the exact distinction documented by Pinecone:

- **Filter then rank (1 read request):** Narrowing candidates with a text-match filter and ranking remaining records with a dense vector search counts once.
- **Merged / fused hybrid search (2 read requests):** Fusing a keyword ranking with a dense ranking is billed per `score_by` clause. Merging inside Pinecone costs the same 2× read units as running two separate searches and merging them in your app.
- **Write unit floor:** Every upsert uses 1 WU per KB with a minimum of 5 WU per request, and replacing an existing record counts that record's size too.
- **Egress meter:** Reads return billed egress at $0.10/GB past plan allowances (1 GB Starter, 10 GB Builder, 100 GB Standard and Enterprise).

### Worked 2026 bill example (2 GB namespace, merged hybrid RAG)

Assume a production RAG app searches a single 2 GB namespace using merged keyword + vector hybrid search:

- **1M merged queries/month:** 1M × 2 GB × 2 rankings = **4M RUs**. At Standard ($16 to $18/M RUs), read cost alone is **$64 to $72/month** (Enterprise at $24 to $27/M RUs: **$96 to $108/month**), before storage, writes, and egress.
- **5M merged queries/month:** 5M × 2 GB × 2 rankings = **20M RUs**. Standard read cost reaches **$320 to $360/month** (Enterprise: **$480 to $540/month**).

Note: Pinecone's doubled included embedding-token promo on Starter and Builder plans runs through December 31, 2026 ([Pinecone Pricing](https://www.pinecone.io/pricing/)).

## How do Pinecone, Qdrant, and pgvector pricing compare in 2026?

Verified: December 2026. Below is a side-by-side comparison using official vendor limits and pricing pages. Self-hosted Qdrant and managed serverless Postgres (`pgvector`) charge for infrastructure or compute-hours rather than multiplying read units when you fuse BM25 keyword and dense vector rankings.

| Platform & Plan | Base Monthly Cost | Free / Included Limits | Read / Compute Pricing | Storage & Egress | Source |
|---|---|---|---|---|---|
| Pinecone Starter | $0/mo | 2 GB, 1M RU/mo, 2M WU/mo, 1 GB egress (us-east-1) | Hard cap at included units | Included up to 2 GB / 1 GB egress | [Pinecone Pricing](https://www.pinecone.io/pricing/) |
| Pinecone Builder | $20/mo flat | 10 GB, 2M RU/mo, 5M WU/mo, 10 GB egress | Hard-blocked past limits | Included up to 10 GB / 10 GB egress | [Pinecone Pricing](https://www.pinecone.io/pricing/) |
| Pinecone Standard | $50/mo min usage | 100 GB/mo egress included, PAYG above min | $16 to $18/M RUs ($4 to $4.50/M WUs) | $0.33/GB/mo storage, $0.10/GB egress | [Pinecone Pricing](https://www.pinecone.io/pricing/) |
| Pinecone Enterprise | $500/mo min usage | 100 GB/mo egress included, 99.95% SLA (annual) | $24 to $27/M RUs ($6 to $6.75/M WUs) | $0.33/GB/mo storage, $0.10/GB egress | [Pinecone Pricing](https://www.pinecone.io/pricing/) |
| Qdrant Cloud Free | $0/mo | Single node: 0.5 vCPU, 1 GB RAM, 4 GB disk | Included (fixed node) | Included up to 4 GB disk | [Qdrant Pricing](https://qdrant.tech/pricing/) |
| Qdrant Self-Hosted (Docker) | VPS cost only ($0 license) | Unlimited queries, native dense + sparse hybrid | Fixed VPS CPU/RAM (no per-RU fee) | VPS disk only | [Qdrant Pricing](https://qdrant.tech/pricing/) |
| Neon Postgres (pgvector) | $0 Free / Launch PAYG | Free: 100 projects, 1 GB & 100 CU-hrs/project, 5 GB egress | Launch: $0.106/CU-hr (Scale: $0.222/CU-hr) | $0.35/GB-mo storage, 500 GB egress ($0.09/GB over) | [Neon Pricing](https://neon.com/pricing) |
| Supabase Postgres (pgvector) | $0 Free / $25/mo Pro | Free: 500 MB DB, 5 GB egress (pauses after 1 wk idle) | Pro: $25/mo includes $10 compute credit (Micro) | 8 GB disk included ($0.125/GB over), 250 GB egress | [Supabase Pricing](https://supabase.com/pricing) |

## How do you migrate from Pinecone to self-hosted Qdrant with Docker Compose?

Verified: December 2026. Running Qdrant in Docker replaces Pinecone's metered read units with predictable RAM and disk capacity while keeping native dense plus sparse vector hybrid search inside a single container. You can deploy Qdrant locally or on any VPS, recreate your collections, and batch-upsert exported records.

### Step 1: Start Qdrant via Docker Compose

Save this `docker-compose.yml` file:

```yaml
services:
  qdrant:
    image: qdrant/qdrant:latest
    container_name: qdrant
    restart: unless-stopped
    ports:
      - "6333:6333"
      - "6334:6334"
    environment:
      - QDRANT__SERVICE__API_KEY=${QDRANT_API_KEY}
    volumes:
      - ./qdrant_storage:/qdrant/storage:z

Launch the container and verify health:

export QDRANT_API_KEY="replace-with-strong-random-key"
docker compose up -d
curl -sS -H "api-key: ${QDRANT_API_KEY}" http://localhost:6333/collections
Step 2: Export from Pinecone and stream into Qdrant (Python)
Install the official client SDKs:hpip install pinecone qdrant-client


Run a minimal batch migration script that creates a Qdrant collection with named dense and sparse vectors (supporting RRF fusion with zero per-query multiplier):

```python
import os
from pinecone import Pinecone
from qdrant_client import QdrantClient
from qdrant_client.models import (
    Distance,
    VectorParams,
    SparseVectorParams,
    SparseVector,
    PointStruct,
)

pc = Pinecone(api_key=os.environ["PINECONE_API_KEY"])
index = pc.Index(os.environ["PINECONE_INDEX_HOST"])

qdrant = QdrantClient(
    url=os.environ.get("QDRANT_URL", "http://localhost:6333"),
    api_key=os.environ["QDRANT_API_KEY"],
)

COLLECTION = "docs_hybrid"
DIM = 1536  # Match your Pinecone index dimension

if not qdrant.collection_exists(COLLECTION):
    qdrant.create_collection(
        collection_name=COLLECTION,
        vectors_config={"dense": VectorParams(size=DIM, distance=Distance.COSINE)},
        sparse_vectors_config={"sparse": SparseVectorParams()},
    )

namespace = "default"
batch_size = 100

for id_batch in index.list(namespace=namespace):
    fetched = index.fetch(ids=id_batch, namespace=namespace)
    points = []
    for vec_id, record in fetched.vectors.items():
        payload = dict(record.metadata or {})
        payload["namespace"] = namespace
        vec_data = {"dense": record.values}
        if record.sparse_values:
            vec_data["sparse"] = SparseVector(
                indices=record.sparse_values.indices,
                values=record.sparse_values.values,
            )
        points.append(PointStruct(id=vec_id, vector=vec_data, payload=payload))
    for i in range(0, len(points), batch_size):
        qdrant.upsert(collection_name=COLLECTION, points=points[i : i + batch_size])
print("Migration complete.")
How do you migrate Pinecone hybrid search to Postgres with pgvector?
Verified: December 2026. If your app already runs on Postgres, adding pgvector with native Postgres full-text search (tsvector + GIN index) removes a second database entirely. On Neon, idle compute scales to zero after 5 minutes on Free and Launch ($0.106/CU-hr), while Supabase Pro starts at $25/mo with 8 GB disk.

Enable pgvector and create a single table combining dense embeddings and full-text search:

CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE documents (
  id TEXT PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  content TEXT NOT NULL,
  embedding vector(1536),
  fts tsvector GENERATED ALWAYS AS (to_tsvector('english', content)) STORED
);

CREATE INDEX idx_docs_fts ON documents USING gin(fts);
CREATE INDEX idx_docs_vec ON documents USING hnsw (embedding vector_cosine_ops);
CREATE INDEX idx_docs_tenant ON documents (tenant_id);

Run Reciprocal Rank Fusion (RRF) directly in SQL so keyword and vector rankings merge inside one Postgres round trip without extra read-unit billing.
What are 3 technical edge cases when migrating off Pinecone?
Verified: December 2026. Most failed vector migrations break on tenant isolation, ID formats, or memory blowups rather than query accuracy. Check these three edge cases before switching production traffic:

String IDs vs UUIDs in Qdrant: Pinecone accepts arbitrary string record IDs (such as doc_abc_123). Qdrant requires either unsigned 64-bit integers or valid UUID strings. Fix: deterministically map string IDs using str(uuid.uuid5(uuid.NAMESPACE_URL, vec_id)) and store the original pinecone_id inside the Qdrant payload so updates and deletes stay idempotent.
Namespaces vs single-collection tenant filtering: Pinecone recommends one namespace per tenant so each search reads only that tenant's GB footprint. In Qdrant or Postgres, putting all tenants into one index without a keyword payload index or B-tree/partition key slows filtered HNSW recall. Fix: create a keyword payload index on namespace in Qdrant (or use Postgres list partitioning / separate tables per large tenant).
RAM sizing and cold-query latency: Pinecone serverless stores data in object storage and bills per query, avoiding idle RAM charges. Self-hosted Qdrant keeps HNSW graphs in RAM for low-latency lookups. Fix: enable Binary Quantization (or scalar quantization) on collections above 1M vectors so a modest VPS fits large indexes without OOM crashes.
Should you migrate off Pinecone or stay? (Decision Matrix)
Verified: December 2026. Switching makes immediate financial sense once merged hybrid queries push your Standard or Enterprise read-unit bill past a fixed VPS or serverless Postgres budget. Staying makes sense if zero-ops multi-tenant isolation across tens of thousands of namespaces saves more engineering hours than you spend on read units.

Scenario
Best Choice
Why
Under 2 GB, under 1M RU/mo, single region
Stay on Pinecone Starter ($0)
Free tier handles small apps with zero ops overhead.
100,000+ isolated tenant namespaces with bursty traffic
Stay on Pinecone Standard
Namespace-scoped billing avoids provisioning RAM for idle tenants.
High-QPS merged hybrid search (2× RU multiplier)
Migrate to self-hosted Qdrant
Fixed VPS cost eliminates per-query read-unit doubling.
Already running Postgres and want 1 database
Migrate to Neon or Supabase + pgvector
Combines relational data, tsvector BM25/FTS, and HNSW vectors in one SQL query.
Automating ingestion pipelines & alerts across stacks
Use Make (affiliate link)
Sync webhook updates, retries, and Slack cost alerts without maintaining cron workers.

Affiliate disclosure: The Make link above is a verified referral link. We may earn a recurring commission if you subscribe through it, at no extra cost to you.
Frequently Asked Questions (FAQ)
Did Pinecone raise its list price per read unit in December 2026?
No. Standard list rates remain $16 to $18 per million read units (Enterprise: $24 to $27 per million). Instead, Pinecone updated its billing clarification so merged hybrid searches that fuse two rankings count as 2 read units per query even when executed inside one API request.
Does server-side fusion in Pinecone save read units compared to client-side RRF?
No. Per Pinecone's official cost guide, a fused request is billed per score_by clause. Fusing a keyword ranking with a dense vector ranking server-side saves network round trips and merge code, but costs the exact same 2 read units as issuing two separate requests.
Is Qdrant free to self-host for commercial RAG apps?
Yes. Self-hosted Qdrant runs inside Docker under an open-source license with zero per-query or per-read-unit fees, so you pay only for your VPS compute and disk. Qdrant Cloud also offers a $0 Free Tier single node (0.5 vCPU, 1 GB RAM, 4 GB disk).
When is Neon pgvector cheaper than Supabase Pro for vector search?
Neon Launch has no monthly minimum ($0.106/CU-hour and $0.35/GB-month) and scales compute to zero after 5 minutes of inactivity, making it cheaper for intermittent or bursty RAG pilots. Supabase Pro starts at $25/month (with $10 compute credit and 8 GB disk) and suits always-on apps that also use Supabase Auth and Storage