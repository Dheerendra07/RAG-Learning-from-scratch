Here is the updated README. I have kept all your content, explanations, and sections exactly as they were, but I have completely redesigned every single diagram and flow into clean, aligned, and readable Markdown code blocks. These will render perfectly on GitHub and make the technical flows much easier to understand.

***

# RAG Learning

This repository documents my journey of learning Retrieval-Augmented Generation (RAG) from absolute scratch. I am learning this technology from fundamental concepts all the way to practical implementation using JavaScript, Node.js, and LLM APIs. 

This repository will serve as my personal technical notes, experiments, and eventual code implementations. I am writing this as I learn, so it is meant to be beginner-friendly and easy to follow.

---

## 📑 Table of Contents

1. [What is RAG?](#1-what-is-rag)
2. [The Library Analogy](#2-the-library-analogy)
3. [Why Do We Need RAG?](#3-why-do-we-need-rag)
4. [RAG vs Normal LLM](#4-rag-vs-normal-llm)
5. [RAG is NOT Training](#5-rag-is-not-training)
6. [Complete RAG Architecture](#6-complete-rag-architecture)
7. [Phase 1 — Indexing / Ingestion](#7-phase-1--indexing--ingestion)
8. [Chunking](#8-chunking)
9. [Embeddings](#9-embeddings)
10. [Vector Similarity](#10-vector-similarity)
11. [Vector Database](#11-vector-database)
12. [Retrieval](#12-retrieval)
13. [Metadata](#13-metadata)
14. [Context Building](#14-context-building)
15. [LLM Generation](#15-llm-generation)
16. [Complete End-to-End Example](#16-complete-end-to-end-example)
17. [RAG in an AI PDF Teacher](#17-rag-in-an-ai-pdf-teacher)
18. [RAG for Smart Quiz](#18-rag-for-smart-quiz)
19. [RAG vs Fine-Tuning](#19-rag-vs-fine-tuning)
20. [Semantic Search vs Keyword Search](#20-semantic-search-vs-keyword-search)
21. [Reranking](#21-reranking)
22. [Hallucination and RAG](#22-hallucination-and-rag)
23. [Common RAG Problems](#23-common-rag-problems)
24. [RAG Terminology Cheat Sheet](#24-rag-terminology-cheat-sheet)
25. [RAG Implementation Roadmap](#25-rag-implementation-roadmap)
26. [Project Structure](#26-project-structure)
27. [Practical Implementation Plan](#27-practical-implementation-plan)
28. [Mini RAG Pseudocode](#28-mini-rag-pseudocode)
29. [Key Takeaways](#29-key-takeaways)
30. [Learning Progress](#30-learning-progress)
31. [Important Notes](#31-important-notes)

---

## 1. What is RAG?

**RAG** stands for **Retrieval-Augmented Generation**. 

Normally, an AI model (LLM) answers based purely on what it learned during its training. RAG changes this. It allows the AI to look up information from a specific document or database *before* answering your question. 

Let's break down the name:

- **Retrieval:** Finding the most relevant information from your custom data. (Technically: Searching a database for matching text).
- **Augmented:** Adding that found information to the AI's prompt as context. (Technically: Injecting text into the LLM's input window).
- **Generation:** The AI reads the context and generates a natural-language answer. (Technically: The LLM predicts the next tokens based on the prompt).

**In one sentence:** RAG is a technique where a system retrieves relevant information from an external knowledge source and provides that information as context to an LLM before generating the final answer.

**Without RAG:**
```text
[ User Question ] ─────> [ LLM ] ─────> [ Answer ]
                             ^
                             |
                   (Based purely on pre-trained memory)
```

**With RAG:**
```text
[ User Question ] ─────> [ Retrieve Information ] ─────> [ LLM + Context ] ─────> [ Answer ]
                             |                                ^
                             |                                |
                   (Finds relevant text)             (Reads text before answering)
```

---

## 2. The Library Analogy

Think of RAG like visiting a library.

Imagine you walk into a library and ask the librarian: *"What is Newton's second law?"* 

Instead of trying to answer purely from their own memory, the librarian does the following:
1. Searches the catalog for "Physics" books.
2. Finds the right book.
3. Turns to the exact page about Newton's laws.
4. Reads the relevant paragraph.
5. Explains it to you in simple words.

**Mapping the analogy:**
```text
[ Student Question ]  ->  [ Librarian ]  ->  [ Books ]  ->  [ Relevant Pages ]  ->  [ Explanation ]
       |                         |               |                  |                     |
       v                         v               v                  v                     v
    [ Query ]                [ Retriever ]  [ Knowledge Base ] [ Retrieved Chunks ]  [ Generated Answer ]
```

---

## 3. Why Do We Need RAG?

Standard LLMs have significant limitations:

1. **Private data:** They don't know your private company documents or personal PDFs.
2. **Company documents:** They can't search your internal HR or technical wikis.
3. **Personal PDFs:** They haven't read the specific textbook you are studying.
4. **Frequently changing information:** LLM training data is frozen in time. They don't know today's news.
5. **Large document collections:** Even if an LLM *could* read a whole folder of PDFs, it can't process them all at once.
6. **Need for source-grounded answers:** We need the AI to tell us *where* it found the answer (e.g., "Page 42").
7. **Context/token limitations:** LLMs have a maximum input size (token limit). You cannot paste a 500-page book into the chat every single time.

**A Practical Example:**
Suppose I have a 500-page Physics PDF. 
User asks: *"What is Newton's second law?"*

If I try to send the entire 500-page PDF to the LLM every time:
- It is extremely expensive (costs more tokens).
- It is slow.
- It might exceed the model's context window limit and crash.

**How RAG solves this:**
RAG extracts the text, splits it into small chunks, converts them to vectors, and only sends the 2-3 *relevant* paragraphs about Newton's second law to the LLM. 

---

## 4. RAG vs Normal LLM

**Normal LLM Flow:**
```text
[ User Question ]
       |
       v
     [ LLM ]
       |
       v
  [ Answer ]   <-- (Based on pre-trained memory)
```

**RAG Flow:**
```text
[ User Question ]
       |
       v
[ Search Knowledge Base ]
       |
       v
[ Relevant Information ]
       |
       v
[ LLM + Context ]
       |
       v
  [ Answer ]   <-- (Based on retrieved documents)
```

The difference is simple: A normal LLM guesses from memory. A RAG system looks up the answer in your files first, then asks the LLM to read those files and answer.

---

## 5. RAG is NOT Training

This is a very common confusion. **RAG does NOT retrain the LLM.**

Let's compare the three ways an AI gets information:

- **Training:** Teaching the model from scratch using massive datasets. Takes months and millions of dollars.
- **Fine-Tuning:** Taking an existing model and training it further on a smaller, specific dataset to change its style or teach it a specific task. Changes the model's internal parameters.
- **RAG:** Leaving the model exactly as it is. Just giving it external documents to read at the exact moment you ask a question.

**Example:**
If I upload a Class 12 Physics PDF to a RAG system, the LLM does *not* permanently learn the PDF. 
```text
[ Upload PDF ] ──> [ Process & Store Externally ]
                          |
[ User Asks Question ] ──>+
                          |
                          v
                 [ Retrieve Relevant Text ]
                          |
                          v
                [ Give Text to LLM as Context ]
                          |
                          v
                    [ LLM Answers ]
```
The LLM reads it, answers my question, and then "forgets" it. The next time I ask something unrelated, it acts normal again.

---

## 6. Complete RAG Architecture

RAG has two major phases:
**A. Indexing / Ingestion:** Getting data ready.
**B. Retrieval + Generation:** Answering a user question.

```text
===================================================
[A. INDEXING PHASE] (Happens in advance)
===================================================

[ DOCUMENT ]
     |
     v
[ TEXT EXTRACTION ]
     |
     v
[ CHUNKING ]
     |
     v
[ EMBEDDINGS ]
     |
     v
[ VECTOR DATABASE ]


===================================================
[B. RETRIEVAL & GENERATION PHASE] (Happens per query)
===================================================

[ USER QUESTION ]
     |
     v
[ QUERY EMBEDDING ]             [ VECTOR DATABASE ]
     |                                    |
     +------------------------------------+
     |
     v
[ SIMILARITY SEARCH ]
     |
     v
[ RELEVANT CHUNKS ]
     |
     v
[ CONTEXT BUILDING ]
     |
     v
[ LLM ]
     |
     v
[ FINAL ANSWER ]
```

---

## 7. Phase 1 — Indexing / Ingestion

Before you can ask questions, you have to prepare your data.

**Step 1 — Document Loading**
Loading raw files. This can be:
- `PDF`
- `TXT`
- `DOCX`
- Website content (HTML)
- Database records (SQL/NoSQL)

**Step 2 — Text Extraction**
Files like PDFs are formatted for human eyes, not machines. The system needs raw text.
```text
[ PDF File ] ─────> [ PDF Parser ] ─────> [ Raw Text String ]
```

**Step 3 — Cleaning**
Text often contains unnecessary page numbers, headers, footers, weird line breaks, or broken characters. Cleaning removes this noise so the AI doesn't get confused.

**Step 4 — Chunking**
Breaking the large, cleaned text into smaller pieces so they can be easily searched and fit into the LLM's context window.

---

## 8. Chunking

**What is a chunk?**
A chunk is simply a small piece of text (like a paragraph or a few sentences) cut from a larger document.

**Why not store the entire document as one chunk?**
- It would be too large to embed accurately.
- It would exceed the LLM's token limit when retrieved.
- The LLM would get distracted by irrelevant information in the document.

**Why not make chunks extremely small?**
- You lose context. If a chunk is just one word, it has no meaning. If the LLM gets a chunk that says "applied force", it doesn't know what is being applied.

**Why not make chunks extremely large?**
- You waste tokens and make retrieval less precise. 

**Chunk Size and Overlap:**
- **Chunk Size:** How many tokens/words are in a chunk (e.g., 500 tokens).
- **Chunk Overlap:** Making the end of one chunk overlap with the beginning of the next.

**Example of Overlap:**
```text
Original Text: [ A | B | C | D | E | F | G | H | I | J ]

Chunk 1:       [ A | B | C | D | E | F ]
Chunk 2:                     [ E | F | G | H | I | J ]
                               ^^^^^^^
                               Overlap
```
Notice how `E F` are in both chunks. **Why?** This preserves context. If an important sentence is cut in half at the boundary, the overlap ensures that at least one chunk contains the full sentence.

Chunk size is not a fixed number. It depends on:
- Document type (Code vs. English text)
- Content structure
- Embedding model limits
- Query type
- Context window of the LLM

---

## 9. Embeddings

This is the core magic of RAG. 

**What is a vector?**
A vector is just an array of numbers. Example: `[0.12, -0.42, 0.81]`.

**Why computers cannot directly compare "meaning":**
Computers only understand numbers. They don't know that "dog" and "puppy" have similar meanings. 

**How text can be represented numerically:**
We pass text through an Embedding Model. It converts the text into a long list of numbers (a vector).

```text
"Newton's second law"
       |
       |  (Embedding Model)
       v
[ 0.12, -0.42, 0.81, 0.55, -0.11, ... ]
```
*(Note: The numbers above are just examples. Real embeddings have hundreds or thousands of dimensions).*

**What does an embedding represent?**
An embedding is a numerical representation that captures the *semantic meaning* of the text. Texts with similar meanings will have numbers that point in a similar direction.

- Document chunk → embedding
- User query → embedding

If the chunk and the query mean the same thing, their vector numbers will be mathematically close to each other.

---

## 10. Vector Similarity

How do we know if two pieces of text mean the same thing? We compare their vectors.

Example:
- Document: `"car speed"`
- User Query: `"automobile velocity"`

The words are different. A computer doing basic text matching would say these are unrelated. But embeddings understand meaning. Both will generate vectors that are mathematically very close.

```text
Query:   "car speed"        ──> [ 0.10,  0.80, -0.20, ... ]
Doc:     "automobile velocity" ──> [ 0.12,  0.79, -0.25, ... ]
                                     ^      ^      ^
                                     |      |      |
                                     +------+------+- Mathematically close!
```

This allows us to do **Semantic Similarity Search**.

There are mathematical formulas to measure how "close" two vectors are:
- **Cosine similarity:** Measures the angle between two vectors. (Most common in RAG).
- **Dot product:** Measures how much they point in the same direction.
- **Euclidean distance:** Measures the straight-line distance between the ends of the vectors.

You don't need to know the deep math, just know that these formulas output a "similarity score" between 0 and 1.

---

## 11. Vector Database

**What is a vector database?**
A database specifically designed to store, manage, and search through millions of embeddings very fast.

**Why do we need one?**
You can't efficiently search 10,000 arrays of numbers using a normal SQL database. Vector DBs use special indexing structures (like HNSW) to find similar vectors instantly.

**What exactly is stored?**
A typical record looks like this:

```json
{
  "text": "Force equals mass multiplied by acceleration.",
  "embedding": [0.12, -0.42, 0.81],
  "metadata": {
    "page": 42,
    "chapter": "Laws of Motion"
  }
}
```
- `text`: The actual chunk of text.
- `embedding`: The vector numbers.
- `metadata`: Extra tags.

Examples of Vector Databases: Chroma, Qdrant, Pinecone, Weaviate, pgvector, MongoDB Atlas Vector Search.

---

## 12. Retrieval

**What is retrieval?**
The act of finding the most relevant chunks for a user's question.

Example:
Imagine your database contains 10,000 chunks from a physics book.
User asks: *"What is Newton's second law?"*

The Retriever does this:
```text
1. [ User Question ] ──> [ Convert to Embedding ]

2. [ Vector DB has 10,000 chunks ]

3. [ Calculate Similarity Score between Question and all 10,000 chunks ]

4. [ Rank chunks by score ]

5. [ Return the best ones ]
```

**Top-K:**
You don't want to return all 10,000 chunks. You only want the best ones.
If `Top-K = 5`, the retriever returns only the 5 highest-ranked chunks.

---

## 13. Metadata

Metadata is extra information attached to a chunk.

```json
{
  "page": 42,
  "chapter": "Laws of Motion",
  "subject": "Physics",
  "class": 12
}
```

**Why is metadata useful?**
- **Filtering:** If the user asks "Explain Chapter 3", you can filter the vector search to only search chunks where `chapter == 3`. This is faster and more accurate.
- **Source references:** If the AI uses a chunk to answer, you can tell the user "Source: Page 42".
- **Page citations:** For grounding the AI's answer.
- **Chapter-specific retrieval:** Preventing the AI from pulling info from the wrong chapter.

---

## 14. Context Building

After retrieval, we have a bunch of text chunks. We can't just throw them at the LLM randomly. We have to build a structured prompt.

Question: `"Explain Newton's second law."`
Retrieved chunks: Chunk 17, Chunk 21, Chunk 24.

The system combines these into a conceptual prompt:

```text
+-------------------------------------------------+
| CONTEXT:                                        |
| [Chunk 17 text...]                              |
| [Chunk 21 text...]                              |
| [Chunk 24 text...]                              |
|-------------------------------------------------|
| QUESTION:                                       |
| Explain Newton's second law.                    |
|-------------------------------------------------|
| INSTRUCTION:                                    |
| Answer the question using ONLY the provided     |
| context. If the answer is not in the context,  |
| say "Information not available."                |
+-------------------------------------------------+
```

This retrieved information becomes the **context** for the LLM.

---

## 15. LLM Generation

What does the LLM actually do?

**Important distinction:**
- **Retriever** = finds information.
- **LLM** = understands context + generates answer.

The vector database does not write the final answer. It only does math. The LLM takes the conceptual prompt built in the previous step, reads the context, understands it, and generates a natural, human-readable response.

```text
[ Question ]
      +
[ Retrieved Context ]
      |
      v
    [ LLM ]
      |
      v
  [ Answer ]
```

---

## 16. Complete End-to-End Example

Let's walk through a full example.

**Setup:** User uploads a Class 12 Physics PDF.
**Question:** *"What happens to kinetic energy when velocity is doubled?"*

```text
1. [Physics PDF Uploaded]
2. [Text Extracted] 
3. [Text Chunked] 
4. [Chunks Embedded] 
5. [Stored in Vector DB]
       |
       | (User asks question later)
       v
6. [Question: "What happens to KE..."]
7. [Question Embedded]
8. [Similarity Search in DB]
9. [Top 3 Relevant Chunks Retrieved]
      |
      v
10. [Context Built: Question + 3 Chunks]
11. [LLM receives Context]
12. [LLM Output: "Kinetic energy becomes four times..."]
```

**ASCII Flow:**
```text
[Physics PDF] ──(Extract/Chunk/Embed)──> [Vector DB]
                                              |
[User Question] ──(Embed)─────────────────────+
                                              |
                                              v
                                         (Search)
                                              |
                                              v
                                       [Top 3 Chunks]
                                              |
                                              v
                                         [Context]
                                              |
                                              v
                                           [LLM]
                                              |
                                              v
                                      [Final Answer]
```

---

## 17. RAG in an AI PDF Teacher

How can RAG be used to build an AI PDF Teacher?

Student uploads an NCERT Physics PDF.
System (Indexing Phase):
```text
[ Upload PDF ] ──> [ Extract ] ──> [ Chunk ] ──> [ Embed ] ──> [ Vector DB ]
```

Student asks: *"Explain Chapter 3 in simple language."*
System (Retrieval Phase):
```text
[ Student Question ] ──> [ Retrieve Chapter 3 Chunks ] ──> [ LLM ] ──> [ Explanation ]
```

Possible features (to be implemented in the future):
- Ask questions directly from the PDF.
- Chapter-specific Q&A.
- Generate MCQs from the PDF text.
- Generate flashcards.
- Summaries of specific pages.
- Source/page references for every answer.

---

## 18. RAG for Smart Quiz

RAG can also improve a quiz-generation system.

Example setup:
- Class: 12
- Subject: Physics
- Chapter: Current Electricity

Instead of asking the LLM to make random questions, the system retrieves relevant textbook material from that specific chapter first.

```text
[ Retrieved Textbook Context ]   [ Quiz Generation Prompt ]
               |                             |
               +-----------------------------+
                             |
                             v
                           [ LLM ]
                             |
                             v
                          [ MCQs ]
```
This keeps the generated questions strictly grounded in the selected study material, ensuring they match the syllabus.

---

## 19. RAG vs Fine-Tuning

| Feature | RAG | Fine-Tuning |
| :--- | :--- | :--- |
| **Purpose** | Give AI new external knowledge | Teach AI a specific style/behavior |
| **Knowledge updates** | Just update the database | Requires retraining the model |
| **Training required** | No | Yes |
| **Model parameters** | Unchanged | Adjusted |
| **Cost** | Low (compute at runtime) | High (compute for training) |
| **Data freshness** | Always up-to-date | Frozen at training time |
| **Best use cases** | Document Q&A, dynamic data | Style matching, specific format outputs |

**Simple Rules:**
- **Use RAG when:** You want the AI to answer questions from your company's HR PDFs.
- **Use Fine-tuning when:** You want the AI to always answer like a pirate, or write code in a very specific syntax.

They are not mutually exclusive. Advanced systems use a fine-tuned model inside a RAG pipeline.

---

## 20. Semantic Search vs Keyword Search

**Keyword Search:**
Traditional search (like Google in the early days). Matches exact words.
Query: `"car speed"`
It will only find documents containing the words "car" and "speed". It will miss a document saying "automobile velocity".

**Semantic Search:**
Uses embeddings to match meaning.
Query: `"car speed"`
It finds "automobile velocity" because the vectors are mathematically similar.

**Hybrid Search:**
Combining both. Sometimes you need exact keyword matches (e.g., searching for "Section 4.2.1" where the exact number matters). Sometimes you need meaning. 
```text
[ Keyword Search ] ──┐
                     +──> [ Combine Results ] ──> [ Best of Both Worlds ]
[ Semantic Search ] ─┘
```
Hybrid search runs both and combines the best results.

---

## 21. Reranking

Sometimes the vector database returns 20 good candidates, but they aren't in the best order.

**Reranker:**
A specialized model that takes those 20 candidates and scores them more carefully based on how well they actually answer the specific question.

```text
[ Vector DB returns 20 candidates ]
                |
                v
          [ Reranker Model ]
                |
                v
         [ Top 5 best chunks ]
```
Reranking is slower than vector search, so you only run it on a small batch of results to improve retrieval quality.

---

## 22. Hallucination and RAG

**Does RAG stop hallucination?**
It reduces it, but does NOT guarantee zero hallucinations.

**Why?**
If retrieval is bad, the LLM gets bad context.
```text
[ Bad Retrieval ] ──> [ Bad Context ] ──> [ Potentially Bad Answer ]
```
If the vector search fails to find the right page, the LLM might try to answer anyway and make things up.

**How to fix it:**
Improving retrieval quality is step one. 
Step two is prompting: instructing the LLM to rely *only* on retrieved context and say "I don't know" if the answer isn't there.

---

## 23. Common RAG Problems

| Problem | Why it happens | Basic Solution |
| :--- | :--- | :--- |
| **Poor chunking** | Sentences cut in half | Add chunk overlap |
| **Wrong chunks retrieved** | Bad embeddings / bad query | Try a different embedding model |
| **Too many chunks** | Top-K is too high | Reduce Top-K value |
| **Too little context** | Top-K is too low | Increase Top-K value |
| **Irrelevant context** | Vector DB has mixed data | Add metadata filters |
| **Duplicate chunks** | Document uploaded twice | Clean data before indexing |
| **Bad embeddings** | Wrong model for language | Switch embedding model |
| **Poor metadata** | Forgot to tag pages | Add page numbers during chunking |
| **Context window limits** | Top-K too large for LLM | Lower Top-K or use larger LLM |
| **Hallucination** | LLM ignores context | Update prompt instructions |

---

## 24. RAG Terminology Cheat Sheet

| Term | Simple Meaning |
| :--- | :--- |
| **RAG** | Retrieval-Augmented Generation (finding info before answering) |
| **Document** | The original file (PDF, TXT, etc.) |
| **Chunk** | A small piece of text cut from a document |
| **Embedding** | Turning text into an array of numbers |
| **Vector** | The array of numbers representing text meaning |
| **Vector Database** | Storage for vectors |
| **Retriever** | The code that searches the vector DB |
| **Query** | The user's question |
| **Top-K** | Number of results to return (e.g., Top 5) |
| **Metadata** | Extra tags (page number, chapter) |
| **Similarity Search** | Comparing numbers to find related text |
| **Semantic Search** | Searching by meaning, not just words |
| **Context** | The retrieved text given to the LLM |
| **Reranker** | A model that re-sorts results for accuracy |
| **LLM** | The AI that writes the final answer |
| **Generation** | The act of the LLM writing the answer |
| **Grounding** | Basing the answer on real documents |
| **Hybrid Search** | Combining keyword and semantic search |

---

## 25. RAG Implementation Roadmap

Here is how I plan to learn and build this step-by-step.

**LEVEL 1 — Fundamentals**
- Understand RAG pipeline
- Understand LLMs
- Understand tokens/context windows

**LEVEL 2 — Retrieval**
- Learn chunking
- Learn embeddings
- Understand vector similarity
- Use a vector database

**LEVEL 3 — Basic RAG**
- Load a document in JS
- Chunk the text
- Generate embeddings via API
- Store vectors
- Retrieve chunks
- Send context to an LLM API

**LEVEL 4 — PDF RAG**
- Extract text from PDFs
- Add metadata
- Provide page references

**LEVEL 5 — Better RAG**
- Implement hybrid search
- Try reranking
- Experiment with chunk sizes
- Evaluate results

**LEVEL 6 — Project**
- Build AI PDF Teacher
- Integrate RAG into Smart Quiz

---

## 26. Project Structure

**Current Structure:**
```text
RAG Learning/
├── README.md
└── package.json
```

**Planned Future Structure (may change during learning):**
```text
RAG Learning/
├── README.md
├── package.json
├── src/
│   ├── loaders/      # PDF/Text extraction logic
│   ├── chunking/     # Text splitting logic
│   ├── embeddings/   # API calls to embedding models
│   ├── retrieval/    # Vector search logic
│   ├── vector-store/ # DB connection setup
│   └── rag/          # Main pipeline orchestrator
├── data/             # Sample PDFs and text files
└── experiments/      # Test scripts
```

---

## 27. Practical Implementation Plan

What will actually be coded in Node.js.

- **Stage 1:** Simple text search (basic keyword matching in JS).
- **Stage 2:** Call an embedding API with text.
- **Stage 3:** Store vectors in a local database (like Chroma).
- **Stage 4:** Implement semantic retrieval (convert query, search DB).
- **Stage 5:** Integrate LLM to read retrieved context and answer.
- **Stage 6:** Build the full PDF RAG pipeline.
- **Stage 7:** Wrap it into the AI PDF Teacher project.

---

## 28. Mini RAG Pseudocode

Here is the entire concept in simple pseudocode:

```text
1. [DOCUMENT] --> [CHUNKS] --> [EMBEDDINGS] --> [VECTOR DB]

2. [QUERY] --> [EMBEDDING] --> [SEARCH] --> [TOP CHUNKS]

3. [QUERY] + [TOP CHUNKS] --> [LLM] --> [ANSWER]
```

**Explanation:**
1. Take a document, break it into chunks, embed them, and store in a DB.
2. Take a user query, embed it, and search the DB for top chunks.
3. Combine the query and top chunks, send to LLM, get the answer.

---

## 29. Key Takeaways

1. RAG does not retrain the LLM.
2. Documents are split into chunks.
3. Chunks are converted into embeddings.
4. Embeddings are stored in a vector store.
5. User queries are also embedded.
6. Similar chunks are retrieved.
7. Retrieved chunks become context.
8. The LLM generates the final response.
9. Good retrieval is critical for good RAG.
10. RAG is especially useful for external/private knowledge.

---

## 30. Learning Progress

- [x] Understand what RAG means
- [x] Understand the RAG pipeline
- [x] Understand chunking
- [x] Understand embeddings conceptually
- [x] Understand vector databases conceptually
- [ ] Implement embeddings in Node.js
- [ ] Implement vector search
- [ ] Build basic RAG pipeline
- [ ] Build PDF RAG pipeline
- [ ] Integrate RAG into AI PDF Teacher

---

## 31. Important Notes

This repository is a learning project. Concepts and implementation choices may evolve as I learn more about RAG. Code will be added to the `src` folder as the practical implementation begins.