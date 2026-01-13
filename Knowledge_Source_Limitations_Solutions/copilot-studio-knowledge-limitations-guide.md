# Microsoft Copilot Studio Knowledge Source Limitations and Solutions

## Executive Summary

Microsoft Copilot Studio provides low-code capabilities for building AI-powered agents, but its default knowledge integration approach has significant limitations that impact retrieval quality for production workloads. This document outlines the known issues, explains what happens behind the scenes, introduces the new Custom Knowledge Source feature as a workaround, and identifies scenarios requiring fully custom data ingestion pipelines.

---

## Table of Contents

1. [Known Issues with Default Knowledge Sources](#known-issues-with-default-knowledge-sources)
2. [Behind the Scenes: How Default Knowledge Ingestion Works](#behind-the-scenes-how-default-knowledge-ingestion-works)
3. [The Custom Knowledge Source Feature](#the-custom-knowledge-source-feature)
4. [Scenarios Requiring Custom Data Ingestion Pipelines](#scenarios-requiring-custom-data-ingestion-pipelines)
5. [Recommended Architecture Patterns](#recommended-architecture-patterns)
6. [Citations and References](#citations-and-references)

---

## Known Issues with Default Knowledge Sources

### 1. No Control Over Chunking Strategy

When files are uploaded directly to Copilot Studio or connected via the built-in Azure AI Search connector, makers have **zero control** over how documents are chunked. The platform uses Microsoft Dataverse for ingestion, which applies undocumented default chunking parameters.

As noted by developer Cédric Mendelin:

> "There is no way to define the query type (keyword, vector or hybrid), activate reranking or add a filter. When configuring the knowledge, you can only define a description and specify whether the knowledge can be called from a topic." [^1]

This is particularly problematic because chunking strategy is one of the most critical factors in RAG (Retrieval-Augmented Generation) quality. Poor chunking leads to:

- Context being split across chunk boundaries
- Loss of semantic coherence within chunks
- Retrieval of irrelevant or partial information
- Incorrect answers when paragraph boundaries matter

### 2. Limited Query Configuration Options

The out-of-the-box Azure AI Search connector in Copilot Studio exposes minimal configuration:

| What You CAN Configure | What You CANNOT Configure |
|------------------------|---------------------------|
| Knowledge source description | Query type (keyword, vector, hybrid) |
| Whether knowledge can be called from a topic | Semantic reranking activation |
| | Filters on search results |
| | Number of results returned |
| | Relevance score thresholds |
| | Field selection (`$select`) |

### 3. Payload Size Limitations

Users have reported that the Azure AI Search connector can return payloads that exceed Copilot Studio's processing limits, resulting in the error:

> "The output returned from the connector was too large to be handled by the agent. Try reducing its size by utilizing available connector filters or by limiting the number of configured action outputs." (Error Code: `AsyncResponsePayloadTooLarge`) [^2]

Microsoft has confirmed this is **permanent expected behavior**, not a bug:

> "Azure AI Search doesn't support built-in filters in Copilot, so we have to manage that at the query or flow level... There is no patch or fix planned from Microsoft—this behavior is permanent." [^2]

### 4. No Filtering Capability

When connecting Azure AI Search as a knowledge source, there is no built-in mechanism to filter results based on metadata fields, even if those fields are configured as filterable in the search index. This prevents common scenarios like:

- Filtering by document date or version
- Restricting results to specific document categories
- Applying security trimming based on user attributes
- Scoping searches to specific departments or regions

A developer on Microsoft Q&A explained the workaround requirement:

> "I have connected Azure AI Search index as knowledge source for Microsoft Copilot Studio agent. My search service consists of lot of filterable fields. Whenever user query in copilot... the copilot needs to do filter first based on intent or query keywords then vector search in filtered documents." The response: "You can use the Teams Toolkit to create a custom Copilot bot that communicates with Azure AI Search and performs filtered and vector searches." [^3]

### 5. Vectorization Requirements Without Control

Copilot Studio requires Azure AI Search indexes to be vectorized, but the "Import and vectorize data" wizard it points users to uses the same auto-generation approach with undocumented defaults:

> "The issue faced was when trying to connect an Azure AI Search index to a Copilot Studio chatbot using the Azure AI Search connector. Even though the connection would show as successful (green checkmark), the page would crash or throw an error when proceeding to the next step... the root cause was trying to connect an index that was not vectorized." [^4]

---

## Behind the Scenes: How Default Knowledge Ingestion Works

### File Upload Path (Dataverse)

When you upload files directly to Copilot Studio, the following process occurs:

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  File Upload    │────▶│  Dataverse       │────▶│  Vector Index   │
│  (PDF, DOCX,    │     │  Ingestion       │     │  (Embeddings)   │
│   TXT, etc.)    │     │  Pipeline        │     │                 │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                               │
                               ▼
                        ┌──────────────────┐
                        │  Chunking        │
                        │  (Undocumented   │
                        │   defaults)      │
                        └──────────────────┘
```

According to Microsoft's official documentation:

> "Files uploaded in Copilot Studio use Microsoft Dataverse to ingest raw files to create indexes and vector embeddings which help provide quality responses for your agents... To improve agent's responses, uploaded files are chunked into pieces for faster processing and vector-indexed to provide semantic matches with the user's query." [^5]

**What you don't control:**
- Chunk size (character or token count)
- Overlap between chunks
- Chunking strategy (fixed-size vs. semantic)
- Which embedding model is used
- How tables, images, or structured content is handled

### Azure AI Search Connector Path

When connecting an existing Azure AI Search index, Copilot Studio acts as a query pass-through with limited options:

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  User Query     │────▶│  Copilot Studio  │────▶│  Azure AI       │
│                 │     │  Orchestrator    │     │  Search Index   │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                               │                        │
                               │                        ▼
                               │                 ┌─────────────────┐
                               │                 │  Search Results │
                               │                 │  (Full payload) │
                               │                 └─────────────────┘
                               │                        │
                               ▼                        ▼
                        ┌──────────────────┐     ┌─────────────────┐
                        │  LLM Response    │◀────│  No filtering,  │
                        │  Generation      │     │  no $top, no    │
                        │                  │     │  reranking      │
                        └──────────────────┘     └─────────────────┘
```

The connector sends queries and receives results, but provides no hooks for:
- Query rewriting or expansion
- Pre-filtering or post-filtering
- Result limiting or pagination
- Relevance score thresholds
- Custom ranking profiles

### The "Import and Vectorize Data" Wizard

When Microsoft documentation recommends using Azure AI Search's "Import and vectorize data" wizard, it creates an auto-generated pipeline:

**Auto-generated objects:**
- Data source (connection to blob storage or OneLake)
- Skillset (including Text Split skill for chunking)
- Index (with vector fields)
- Indexer (to run the pipeline)

**Default Text Split Skill parameters** (when not customized):
- `textSplitMode`: "pages"
- `maximumPageLength`: Undocumented default (Microsoft recommends 512 tokens / ~2,000 characters)
- `pageOverlapLength`: Undocumented default (Microsoft recommends 25% overlap)

Microsoft warns against modifying these auto-generated objects:

> "Introducing an error or incompatibility can break the pipeline." [^6]

---

## The Custom Knowledge Source Feature

### Overview

The Custom Knowledge Source feature, introduced in late 2024, provides a workaround for the limitations described above. It uses the `OnKnowledgeRequested` trigger to intercept knowledge requests and route them to custom endpoints.

As the Microsoft CAT team explains:

> "While Copilot Studio offers built-in knowledge sources like SharePoint and Dataverse, you might need to connect to your own search endpoints—perhaps a proprietary search API, or even a Microsoft Service like Azure AI Search, while maintaining full control over the search query." [^7]

### How It Works

The Custom Knowledge Source uses a special YAML-based topic trigger:

```yaml
kind: AdaptiveDialog
beginDialog:
  kind: OnKnowledgeRequested
  id: main
  intent: {}
  actions:
    # Custom actions to call your search endpoint
  inputType: {}
  outputType: {}
```

When the orchestrator determines knowledge retrieval is needed, topics with `OnKnowledgeRequested` trigger are invoked, providing access to special system variables:

| Variable | Description |
|----------|-------------|
| `System.SearchQuery` | Rewritten query optimized for semantic search |
| `System.KeywordSearchQuery` | Rewritten query optimized for lexical/keyword search |
| `System.SearchResults` | Output variable for formatted search results |

### Implementation Pattern

The recommended implementation uses the Power Platform Semantic Hybrid Search connector instead of the built-in knowledge connector:

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  User Query     │────▶│  OnKnowledge     │────▶│  Power Platform │
│                 │     │  Requested       │     │  AI Search      │
│                 │     │  Topic           │     │  Connector      │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                                                        │
                               ┌────────────────────────┘
                               ▼
                        ┌──────────────────┐
                        │  Configure:      │
                        │  - Query type    │
                        │  - Filters       │
                        │  - Top N results │
                        │  - Reranking     │
                        │  - Field select  │
                        └──────────────────┘
                               │
                               ▼
                        ┌──────────────────┐
                        │  Parse & Format  │
                        │  Results for     │
                        │  System.Search   │
                        │  Results         │
                        └──────────────────┘
```

### Configuration Options Unlocked

With Custom Knowledge Sources, you gain control over:

| Capability | How to Configure |
|------------|------------------|
| Query type | Select Hybrid, Vector, or Keyword in connector |
| Semantic reranking | Enable in connector options |
| Filters | Pass OData filter expressions |
| Result limiting | Set `$top` parameter |
| Field selection | Specify `$select` fields |
| Score thresholds | Filter results by `rerankScore` (0-4 range) |

Example of filtering by reranker score:

> "I also added a filter to ensure that only documents with a rerankScore greater than 2.5 are added. (Reranking scores are within the range 0–4)" [^1]

### Required Result Format

Custom Knowledge Sources must return results in a specific schema:

```json
{
  "Content": "The search snippet or text excerpt (mandatory)",
  "ContentLocation": "URL of the full document (optional)",
  "Title": "Title of the document or search result (optional)"
}
```

Copilot Studio uses up to **15 snippets** from `System.SearchResults` to generate a response. If multiple `OnKnowledgeRequested` topics exist, the 15-snippet limit applies across all of them combined. [^7]

### Limitations of Custom Knowledge Sources

While Custom Knowledge Sources solve query-time problems, they do **not** address:

1. **Chunking strategy** - Documents must still be chunked before indexing
2. **Embedding model selection** - Determined at index creation time
3. **Document parsing** - Complex documents still need preprocessing
4. **Index schema design** - Must be designed before connecting

This means Custom Knowledge Sources are a **query-time solution**, not an ingestion-time solution. The quality of your index still depends entirely on how documents were processed before indexing.

---

## Scenarios Requiring Custom Data Ingestion Pipelines

### When Default Chunking Fails

The following scenarios require custom chunking strategies that cannot be achieved with Copilot Studio's default approach or Azure AI Search's auto-generation:

#### 1. Documents with Complex Structure

**Problem:** Fixed-size chunking breaks semantic boundaries.

Documents like technical manuals, legal contracts, and research papers have hierarchical structures where meaning depends on section context. Fixed-size chunking at arbitrary character counts can split:

- A definition from its term
- A clause from its conditions
- A table from its header row
- A figure from its caption

**Solution:** Use Azure Document Intelligence's Layout model for structure-aware chunking:

> "By using the Document Layout skill, you can chunk content based on document structure, capturing headings and chunking the content body based on semantic coherence, such as paragraphs and sentences." [^8]

#### 2. Documents with Tables and Structured Data

**Problem:** Tables become garbled when chunked by character count.

When a table spans multiple chunks, the relationship between headers and data cells is lost. The LLM receives fragments like:

```
Chunk 1: "| Product | Price | Quantity |"
Chunk 2: "| Widget A | $10.00 |"
Chunk 3: "| 500 | Widget B | $15.00 | 300 |"
```

**Solution:** Use Document Intelligence to extract tables as discrete units:

> "You can use the Markdown content from the Layout model to split documents based on paragraph boundaries, create specific chunks for tables, and fine-tune your chunking strategy to improve the quality of the generated responses." [^9]

#### 3. Multi-Modal Documents (Text + Images)

**Problem:** Images are ignored or poorly described.

Default chunking extracts text only. Diagrams, charts, screenshots, and infographics that contain critical information are either:
- Completely ignored
- Converted to meaningless placeholder text
- Described inaccurately by generic OCR

**Solution:** Use Azure AI Vision multimodal embeddings or custom image verbalization:

> "The searchable content produced from the Document Layout skill is plain text but you can apply integrated vectorization to generate embeddings for any field in your source documents, including images." [^8]

#### 4. Documents Requiring Domain-Specific Parsing

**Problem:** Generic parsing misses domain semantics.

Examples include:
- **Medical records:** Medication dosages split from drug names
- **Financial reports:** Numbers separated from their context
- **Legal documents:** Cross-references broken across chunks
- **Code documentation:** Code blocks split mid-function

**Solution:** Build custom skills using Azure Functions or AML:

> "If your documents exhibit specific patterns or require specialized processing, training custom machine learning models with Azure Machine Learning can enhance extraction and chunking." [^10]

#### 5. Large Document Collections Requiring Metadata Enrichment

**Problem:** No metadata for filtering or faceting.

When thousands of documents are indexed without metadata enrichment, users cannot:
- Filter by date, author, department, or document type
- Facet search results for exploration
- Apply security trimming based on document classification

**Solution:** Build an enrichment pipeline with custom skills:

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Source         │────▶│  Document        │────▶│  Custom         │
│  Documents      │     │  Intelligence    │     │  Enrichment     │
│                 │     │  (Layout/OCR)    │     │  Skills         │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                                                        │
                               ┌────────────────────────┘
                               ▼
                        ┌──────────────────┐
                        │  Metadata:       │
                        │  - Classification│
                        │  - Entity extract│
                        │  - Date parsing  │
                        │  - Author detect │
                        └──────────────────┘
                               │
                               ▼
                        ┌──────────────────┐
                        │  Semantic        │
                        │  Chunking +      │
                        │  Vectorization   │
                        └──────────────────┘
                               │
                               ▼
                        ┌──────────────────┐
                        │  Azure AI Search │
                        │  Index           │
                        └──────────────────┘
```

#### 6. Documents Requiring Overlap Tuning

**Problem:** Default overlap may be too small or too large.

Microsoft recommends 25% overlap (~128 tokens for 512-token chunks), but optimal overlap depends on:
- Document type (technical vs. narrative)
- Query patterns (fact lookup vs. summarization)
- Chunk size chosen

**Solution:** Manually configure Text Split skill or use custom chunking:

> "User queries: Larger chunks and overlapping strategies help preserve context and semantic richness for queries that target specific information." [^11]

### Recommended Custom Pipeline Architecture

For production workloads requiring quality control, build a custom pipeline using the "search index knowledge source" approach:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Custom Ingestion Pipeline                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐          │
│  │ Document    │───▶│ Document    │───▶│ Custom      │          │
│  │ Source      │    │ Intelligence│    │ Chunking    │          │
│  │ (Blob/ADLS) │    │ Layout API  │    │ Logic       │          │
│  └─────────────┘    └─────────────┘    └─────────────┘          │
│                                               │                  │
│                                               ▼                  │
│                     ┌─────────────┐    ┌─────────────┐          │
│                     │ Metadata    │◀───│ Chunk       │          │
│                     │ Enrichment  │    │ Validation  │          │
│                     └─────────────┘    └─────────────┘          │
│                            │                                     │
│                            ▼                                     │
│                     ┌─────────────┐    ┌─────────────┐          │
│                     │ Embedding   │───▶│ Azure AI    │          │
│                     │ Generation  │    │ Search      │          │
│                     │ (Azure OAI) │    │ Index       │          │
│                     └─────────────┘    └─────────────┘          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Copilot Studio Agent                          │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Custom Knowledge Source (OnKnowledgeRequested)          │    │
│  │  - Connects to custom Azure AI Search index              │    │
│  │  - Full control over query parameters                    │    │
│  │  - Filtering, reranking, result limiting                 │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

### Implementation Tools and Libraries

| Component | Recommended Tool | Purpose |
|-----------|------------------|---------|
| Document parsing | Azure Document Intelligence | Extract text, tables, structure |
| Semantic chunking | LangChain + MarkdownHeaderTextSplitter | Structure-aware chunking |
| Custom chunking | Python custom skill / Azure Function | Domain-specific logic |
| Embeddings | Azure OpenAI (text-embedding-3-large) | Vector generation |
| Index management | Azure AI Search SDK | Index creation and updates |
| Query interface | Custom Knowledge Source | Copilot Studio integration |

Example using LangChain with Azure Document Intelligence:

```python
from langchain_community.document_loaders import AzureAIDocumentIntelligenceLoader
from langchain.text_splitter import MarkdownHeaderTextSplitter

# Load document with structure preservation
loader = AzureAIDocumentIntelligenceLoader(
    file_path="document.pdf",
    api_key=key,
    api_endpoint=endpoint,
    api_model="prebuilt-layout"
)
docs = loader.load()

# Split by semantic structure (headers)
headers_to_split_on = [
    ("#", "Header 1"),
    ("##", "Header 2"),
    ("###", "Header 3"),
]
splitter = MarkdownHeaderTextSplitter(headers_to_split_on=headers_to_split_on)
chunks = splitter.split_text(docs[0].page_content)
```

[^9]

---

## Recommended Architecture Patterns

### Pattern 1: Simple Documents, Low Volume

**Use Case:** FAQ documents, simple policies, basic knowledge bases

**Approach:** Accept Copilot Studio defaults with Custom Knowledge Source for query control

```
Documents → Copilot Studio Upload → Custom Knowledge Source Query
```

**Trade-offs:**
- ✅ Fastest to implement
- ✅ No Azure resources to manage
- ❌ No chunking control
- ❌ Limited to simple document types

### Pattern 2: Complex Documents, Quality Critical

**Use Case:** Technical documentation, legal contracts, regulated content

**Approach:** Full custom pipeline with search index knowledge source

```
Documents → Document Intelligence → Custom Chunking → Azure AI Search → Custom Knowledge Source
```

**Trade-offs:**
- ✅ Full control over chunking and enrichment
- ✅ Production-grade quality
- ❌ Higher implementation effort
- ❌ More Azure resources to manage

### Pattern 3: Hybrid Approach

**Use Case:** Mixed document types with varying complexity

**Approach:** Route documents to appropriate pipeline based on type

```
Simple docs → Copilot Studio defaults
Complex docs → Custom pipeline → Azure AI Search
Both → Custom Knowledge Source (unified query interface)
```

**Trade-offs:**
- ✅ Optimized cost/quality balance
- ✅ Flexibility for different document types
- ❌ More complex routing logic
- ❌ Multiple pipelines to maintain

---

## Citations and References

[^1]: Mendelin, Cédric. "Azure AI Search in Copilot Studio: The Right Way with Custom Knowledge Sources." *Medium - Data Science Collective*, November 2025. https://medium.com/data-science-collective/azure-ai-search-in-copilot-studio-the-right-way-with-custom-knowledge-sources-ff0f62ffccc2

[^2]: Microsoft Q&A. "Issues with Copilot Studio connector to Azure AI Search." Microsoft Learn, May 2025. https://learn.microsoft.com/en-us/answers/questions/2277098/issues-with-copilot-studio-connector-to-azure-ai-s

[^3]: Microsoft Q&A. "Microsoft Copilot Studio filtering." Microsoft Learn, 2025. https://learn.microsoft.com/en-us/answers/questions/2236158/microsoft-copilot-studio-filtering

[^4]: Microsoft Q&A. "Unable to connect Azure AI Search to Knowledge of an Agent." Microsoft Learn, 2025. https://learn.microsoft.com/en-us/answers/questions/2246770/unable-to-connect-azure-ai-search-to-knowledge-of

[^5]: Microsoft. "Unstructured data as a knowledge source." Microsoft Copilot Studio Documentation. https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-unstructured-data

[^6]: Microsoft. "Create a knowledge source in Azure AI Search." Microsoft Learn - Azure AI Search Documentation. https://learn.microsoft.com/en-us/azure/search/search-how-to-create-knowledge-source

[^7]: Microsoft CAT Team. "Connecting to Custom Knowledge Sources in Copilot Studio." The Custom Engine Blog, September 2025. https://microsoft.github.io/mcscatblog/posts/copilot-studio-custom-knowledge-source/

[^8]: Microsoft. "Chunk and vectorize by document layout." Microsoft Learn - Azure AI Search Documentation. https://learn.microsoft.com/en-us/azure/search/search-how-to-semantic-chunking

[^9]: Microsoft. "Retrieval-Augmented Generation (RAG) with Azure Document Intelligence." Microsoft Learn - Azure AI Services Documentation. https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept/retrieval-augmented-generation

[^10]: Microsoft Q&A. "Chunking Strategy." Microsoft Learn, 2024. https://learn.microsoft.com/en-us/answers/questions/2138364/chunking-strategy

[^11]: Microsoft. "Chunk documents for vector search." Microsoft Learn - Azure AI Search Documentation. https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents

### Additional Resources

- Microsoft. "Knowledge sources summary." Copilot Studio Documentation. https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-copilot-studio

- Microsoft. "Add Azure AI Search as a knowledge source." Copilot Studio Documentation. https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-azure-ai-search

- Microsoft. "Develop a RAG Solution - Chunking Phase." Azure Architecture Center. https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-chunking-phase

- Microsoft. "Integrated vectorization in Azure AI Search." Microsoft Learn. https://learn.microsoft.com/en-us/azure/search/vector-search-integrated-vectorization

- Nullpointer Blog. "Custom knowledge sources in Copilot Studio." October 2025. https://nullpointer.se/2025/10/18/custom-knowledge-copilot-studio.html

- Microsoft Power Platform Blog. "Knowledge in Microsoft Copilot Studio." March 2025. https://www.microsoft.com/en-us/power-platform/blog/2025/03/27/knowledge-in-microsoft-copilot-studio/

---

## Document Information

| Attribute | Value |
|-----------|-------|
| Version | 1.0 |
| Last Updated | January 2026 |
| Author | Technical Documentation |
| Status | Current |

---

*This document reflects the state of Microsoft Copilot Studio and Azure AI Search as of January 2026. Features and limitations may change with subsequent platform updates.*
