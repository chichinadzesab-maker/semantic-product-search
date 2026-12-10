# Semantic product search

Type *"something for my son who plays football"* and get the jersey and the boots, even though neither description contains the word "son".

A small Express API for meaning-based search over a product catalogue. You upload a CSV, each product's name and description is embedded with OpenAI `text-embedding-3-small` (1536-d), and the vectors go to a Pinecone index with the product's metadata attached. A search embeds the query the same way and returns the 8 nearest products by cosine similarity, with their scores.

## API

| | |
|---|---|
| `POST /upload` (multipart `file`) | Index a CSV with columns `id,name,description,price,image,url`. It handles BOM-prefixed headers from Excel and skips empty rows. |
| `POST /search` `{"query": "..."}` | Returns `{ products: [{ id, score, name, description, price, image, url }] }` |

```bash
npm install
cp .env.example .env       # OPENAI_API_KEY, PINECONE_API_KEY, PINECONE_INDEX_NAME (dimension 1536, cosine)
npm start                  # http://localhost:3000
curl -F file=@products.csv localhost:3000/upload
curl -H "Content-Type: application/json" -d '{"query":"gift for a kid who loves football"}' localhost:3000/search
```

`products.csv` is a 19-item demo catalogue.

## What I'd change next

Products are embedded one request at a time. The embeddings endpoint accepts arrays, so batching ~100 per call (and upserting in batches) would make indexing a large catalogue roughly 100× faster. Pinecone metadata filters would also allow combining meaning with hard constraints like "under $40".
