# Business Identification & Image Verification System

## High-Level Architecture and Workflow

**Version:** 1.0\
**Scale:** Approximately 250,000 businesses

**Goal:** Identify each business, discover its images, extract visible
text using OCR, and verify whether each image is associated with the
correct business.

------------------------------------------------------------------------

## 1. High-Level Architecture Diagram

``` mermaid
flowchart TD
    A["Input CSV<br/>250K businesses"] --> B["CSV Ingestion<br/>Validate and normalize"]
    B --> C[("PostgreSQL<br/>Business records")]
    B --> D["BullMQ + Redis<br/>Job queue"]
    D --> E["Business Identity Agent<br/>Find the correct business"]
    E --> F["Search API<br/>Find candidate websites"]
    F --> G{"Business identity verified?"}
    G -->|No / uncertain| H["Manual review / Failed"]
    G -->|Yes| I["Lightpanda<br/>Visit official website"]
    I --> J["Website Extraction<br/>Business details + image URLs"]
    J --> K["Image Downloader"]
    K --> L["Sharp<br/>Validate and deduplicate"]
    L --> M["OCRia<br/>Extract text from images"]
    M --> N["Business Matching Engine<br/>Compare evidence with target business"]
    N --> O{"Verification result"}
    O -->|High confidence| P["Verified images"]
    O -->|Uncertain| Q["Manual review"]
    O -->|Mismatch| R["Rejected images"]
    P --> S[("PostgreSQL<br/>Results and evidence")]
    Q --> S
    R --> S
    S --> T["CSV Export / Final Dataset"]
```

## 2. End-to-End Workflow

### Step 1 --- Input CSV

Upload a CSV containing business name, Place ID, phone number, address
and optional coordinates. The ingestion service validates and normalizes
records, applies the duplicate policy, saves them in PostgreSQL and
creates processing jobs.

### Step 2 --- Business Identity Agent

The agent searches using the business name, phone number and address. It
finds candidate websites and public profiles, compares their details
with the input record, selects the most likely official website, and
stores supporting evidence and identity confidence.

**Decision:** Verified identity proceeds to extraction. Uncertain or
failed identity is recorded for review or retry.

### Step 3 --- Website Extraction with Lightpanda

Lightpanda visits the identified website and relevant pages such as
Home, About, Contact, Gallery, Services and Locations. It extracts
business details, image URLs, alt text, surrounding text and source page
URLs.

### Step 4 --- Image Download and Validation

The image service downloads candidates. Sharp checks file integrity,
format, dimensions and size. The service generates hashes to detect
duplicates. Invalid images are rejected with a reason.

### Step 5 --- OCR with OCRia

OCRia processes valid images and extracts readable text such as business
names, phone numbers, addresses and other visible text. An image with no
readable text is not automatically accepted or rejected; it simply has
no positive OCR match evidence.

### Step 6 --- Business Matching Engine

The matching engine compares: - Business name similarity. - Phone number
match. - Address similarity. - Image source website relevance. - Image
metadata and surrounding page text.

It calculates a confidence score and applies configurable decision
rules. Conflicting evidence can trigger rejection or manual review.

### Step 7 --- Final Results

  -----------------------------------------------------------------------
  Status                              Meaning
  ----------------------------------- -----------------------------------
  **Verified**                        Strong evidence links the image to
                                      the business.

  **Review**                          Evidence is incomplete or
                                      ambiguous.

  **Rejected**                        Image is unrelated, invalid or has
                                      conflicting evidence.
  -----------------------------------------------------------------------

Save the image URL, source URL, OCR output, confidence score, decision
and supporting evidence. Export the results to CSV.

## 3. Technology Stack

  -----------------------------------------------------------------------
  Layer / Component       Technology              Purpose
  ----------------------- ----------------------- -----------------------
  Backend                 **Node.js**             Main application,
                                                  services and workers

  Agent orchestration     **Node.js + LLM**       Business discovery and
                                                  ambiguous identity
                                                  decisions

  Business discovery      **Search API / provider Find candidate websites
                          (TBD)**                 and public business
                                                  sources

  Browser automation      **Lightpanda**          Navigate websites and
                                                  extract page
                                                  information

  Job queue               **BullMQ**              Schedule and distribute
                                                  background jobs

  Queue storage           **Redis**               BullMQ queue and job
                                                  coordination

  Database                **PostgreSQL**          Store businesses,
                                                  sources, images and
                                                  results

  Image processing        **Sharp**               Validate, inspect and
                                                  process image files

  OCR                     **OCRia**               Extract text from
                                                  images

  Matching                **Node.js + fuzzy       Compare names, phones,
                          matching**              addresses and source
                                                  evidence

  Similarity support      **Embeddings            Improve matching of
                          (optional)**            name/text variations

  Image deduplication     **SHA-256 + perceptual  Detect exact and
                          hashing**               visually similar
                                                  duplicates

  File storage            **S3-compatible object  Retain image files when
                          storage (optional)**    required

  Containerization        **Docker**              Package API and worker
                                                  services

  Monitoring              **Prometheus + Grafana  Monitor queues,
                          (planned)**             workers, failures and
                                                  throughput

  Output                  **CSV / PostgreSQL**    Deliver verified
                                                  results and audit
                                                  records
  -----------------------------------------------------------------------

**Technology notes** - Select the search provider based on coverage,
pricing, quotas and terms. - Validate Lightpanda's current automation
interface and compatibility during implementation. - Confirm OCRia's
API/runtime, model, deployment requirements and licence before
integration. - Embeddings are optional; the first matching engine can
start with deterministic and fuzzy matching. - Object storage is
optional for the MVP if image bytes are processed temporarily and
retention requirements permit it.

## 4. Processing 250K Businesses

The system uses asynchronous workers rather than processing every
business sequentially.

``` mermaid
flowchart LR
    A["250K businesses"] --> B["BullMQ queues"]
    B --> C["Identity workers"]
    B --> D["Browser workers"]
    B --> E["Image workers"]
    B --> F["OCR workers"]
    B --> G["Matching workers"]
    C --> H[("PostgreSQL")]
    D --> H
    E --> H
    F --> H
    G --> H
```

-   One primary processing job is created per business.
-   A business can produce multiple image-processing jobs.
-   Each stage has its own worker pool and concurrency setting.
-   Failed jobs can retry without restarting completed stages.
-   Browser and search requests are rate-limited per domain/provider.
-   Worker concurrency is tuned using pilot measurements.

## 5. Core Design Principles

1.  **Verify before trusting:** A search result or image URL is a
    candidate, not proof.
2.  **Use agents selectively:** The LLM helps discover and identify
    businesses; deterministic code handles repeatable processing and
    scoring.
3.  **Preserve evidence:** Save source URLs, extracted details, OCR
    output and reasons for every decision.
4.  **Make stages restartable:** An OCR failure should not repeat
    business discovery or crawling.
5.  **Keep components replaceable:** Search, browser and OCR
    integrations should sit behind adapters.
6.  **Pilot before scaling:** Test on 500--1,000 representative
    businesses, audit accuracy, tune thresholds and then scale toward
    250K.

## 6. Initial Build Order

1.  Set up Node.js, PostgreSQL, Redis, BullMQ and Docker.
2.  Implement CSV ingestion and business job creation.
3.  Build the Business Identity Agent and connect a search provider.
4.  Integrate Lightpanda to extract candidate image URLs.
5.  Build image downloading, validation and deduplication.
6.  Integrate OCRia.
7.  Implement the matching engine and three verification outcomes.
8.  Export results and run a 500--1,000-business pilot.

**MVP outcome:** An end-to-end pipeline that takes business records and
produces traceable verified, review and rejected image records.
