# Consultant User Story Automation System
> AI-powered pipeline that turns meeting transcripts into structured Excel user stories
> 100% local, private, and free to run

---

## 🎯 Problem We're Solving

Consultants waste hours turning messy meeting notes into structured user stories. Worse, across **20-50+ meetings**, decisions change, requirements evolve, and things get missed or duplicated.

This system automates the entire process:
- Reads all meeting transcripts intelligently
- Remembers what was decided across all meetings
- Detects when things change or conflict
- Outputs clean, structured user stories in Excel format

---

## 🏗️ Architecture Overview

```
SharePoint (download manually)
        ↓
Drop into Watch Folder on Mac Mini
        ↓
n8n (local) picks up new files
        ↓
Qwen via Ollama reads & chunks transcripts
        ↓
Qdrant (local vector DB) stores meeting memory
        ↓
RAG pulls only relevant context per topic
        ↓
Qwen analyzes + detects changes/conflicts
        ↓
Claude API writes polished English user stories
        ↓
Excel file generated → upload back to SharePoint
```

---

## 🖥️ Tech Stack

| Layer | Tool | Why | Cost |
|---|---|---|---|
| Automation | **n8n** (local) | Orchestrates everything, has Ollama + Qdrant nodes | Free |
| File input | **Local watch folder** | Simple drop zone from SharePoint downloads | Free |
| AI brain | **Qwen via Ollama** | Strong at document analysis, runs locally | Free |
| Vector memory | **Qdrant** (local Docker) | Lightweight, n8n built-in node, handles 1000s of meetings | Free |
| User story writing | **Claude API** | Best English business writing quality | ~cents per project |
| Output | **Excel (.xlsx)** | Matches your existing template | Free |

---

## 💻 Hardware Requirements

**Your Mac Mini 16GB is sufficient:**

| Model | RAM Usage | Recommendation |
|---|---|---|
| Qwen 7B | ~8GB | ✅ Good enough |
| Qwen 14B | ~16GB | ⚠️ Tight but possible |
| Gemma | ~4GB | ❌ Not recommended for this task |

**Recommended:** Run **Qwen 7B** to leave headroom for n8n + Qdrant.

---

## 🔄 Two Build Options

### Option A — 100% Local (Free, Fully Private)
```
Qdrant + Qwen 7B/14B → Excel output
```
- ✅ Zero cost
- ✅ No internet required
- ✅ 100% private — data never leaves your machine
- ⚠️ Good English quality (not perfect)

### Option B — Hybrid (Best Quality) ⭐ Recommended
```
Qdrant + Qwen (reading/RAG) → Claude API (writing) → Excel output
```
- ✅ Near-perfect English user story quality
- ✅ Qwen does all heavy reading locally (free)
- ✅ Only clean summary sent to Claude (very low cost)
- ✅ Pennies per project in API costs
- ⚠️ Needs internet for Claude API call only

---

## 📋 n8n Flow — Phase 1 (MVP)

### Nodes in order:

1. **Watch Folder trigger**
   - Watches local folder for new `.txt` / `.docx` / `.pdf` files
   - Triggers when new transcript is dropped

2. **File Reader node**
   - Reads transcript content
   - Extracts plain text

3. **Text Splitter node**
   - Chunks transcript into ~500 token pieces
   - Preserves context with 50 token overlap

4. **Ollama Embeddings node**
   - Generates embeddings using Qwen
   - Converts text chunks to vectors

5. **Qdrant node (store)**
   - Stores vectors + original text
   - Tags with meeting date, file name, project name

6. **Ollama Chat node (Qwen)**
   - RAG query: pulls relevant chunks per topic
   - Prompt: analyze decisions, changes, conflicts
   - Returns structured JSON summary

7. **Claude API node** *(Option B only)*
   - Receives clean JSON summary from Qwen
   - Writes polished user stories in consistent format
   - Returns structured Excel-ready data

8. **Excel Generator node**
   - Maps AI output to your Excel template columns
   - Handles create new OR update existing rows

9. **File Save node**
   - Saves Excel to output folder
   - Ready to upload back to SharePoint

---

## 📊 Excel Output Format

Recommended columns for your user story template:

| Column | Description | Example |
|---|---|---|
| **Epic** | High-level feature group | User Authentication |
| **User Story ID** | Unique identifier | US-001 |
| **User Story** | As a [user], I want [goal], so that [reason] | As a consultant, I want to upload transcripts... |
| **Acceptance Criteria** | Given/When/Then format | Given I am logged in, When I upload a file... |
| **Priority** | MoSCoW | Must Have / Should Have / Could Have |
| **Story Points** | Effort estimate | 3 |
| **Source Meeting** | Which meeting this came from | Meeting_2024_03_15.txt |
| **Status** | Current state | New / Updated / Conflicted |
| **Change Notes** | What changed vs previous version | Priority changed from Should to Must |
| **Last Updated** | Date of last change | 2024-03-15 |

---

## 🧠 RAG Strategy

**Why RAG matters for 50+ meetings:**

Without RAG, Qwen reads every transcript every time → slow and hits context limits.

With RAG:
- Each meeting is chunked and stored as vectors in Qdrant
- When generating user stories for topic X, only relevant chunks are pulled
- Works efficiently even with 200+ meetings

**Chunking strategy:**
- Chunk size: 500 tokens
- Overlap: 50 tokens
- Metadata per chunk: meeting date, file name, project, speaker (if available)

---

## 🔍 Conflict Detection Logic

This is the most valuable part of the system. The AI prompt instructs Qwen to:

1. **Compare** new meeting decisions against stored vectors
2. **Flag** when something contradicts a previous decision
3. **Track** when requirements are updated (not just added)
4. **Mark** Excel rows with status: `New` / `Updated` / `Conflicted`

**Example prompt structure:**
```
You are analyzing meeting transcripts for a consulting project.

Context from previous meetings (via RAG):
{relevant_chunks}

New meeting transcript:
{new_transcript}

Your knowledge base (MD files):
{knowledge_context}

Task:
1. Extract all decisions, requirements, and user needs
2. Compare against previous meeting context
3. Flag any conflicts or changes
4. Output structured JSON following this schema: {schema}
```

---

## 📁 Knowledge Base (MD Files)

You mentioned having MD knowledge files. These should be:

- Stored in a dedicated `/knowledge` folder on Mac Mini
- Loaded into Qdrant as a separate collection (not mixed with transcripts)
- Tagged as `type: knowledge` vs `type: transcript`
- Re-indexed whenever you update them

**Types of knowledge files that help most:**
- Product documentation
- Technical glossary
- Existing user story examples
- Business rules and constraints
- Personas and user types

---

## 🚀 Build Phases

### Phase 1 — MVP (Get value immediately)
- [ ] Install n8n locally on Mac Mini
- [ ] Install Qdrant via Docker
- [ ] Set up watch folder
- [ ] Connect Ollama (Qwen) to n8n
- [ ] Basic transcript → user story → Excel flow
- [ ] No conflict detection yet

### Phase 2 — Memory & RAG
- [ ] Add Qdrant vector storage to flow
- [ ] Implement chunking and embedding
- [ ] RAG query before generating user stories
- [ ] Add meeting metadata tagging

### Phase 3 — Intelligence
- [ ] Add Claude API for English writing quality
- [ ] Implement conflict detection logic
- [ ] Excel update logic (edit existing rows, not just append)
- [ ] Knowledge base MD file indexing

### Phase 4 — Polish
- [ ] Add email/Teams notification when new stories generated
- [ ] Dashboard to view what changed across meetings
- [ ] Auto-prioritization suggestions

---

## 🛠️ Installation Steps (Mac Mini)

### 1. Install n8n
```bash
npm install -g n8n
n8n start
# Opens at http://localhost:5678
```

### 2. Install Qdrant via Docker
```bash
docker pull qdrant/qdrant
docker run -p 6333:6333 -v ~/qdrant_storage:/qdrant/storage qdrant/qdrant
# Runs at http://localhost:6333
```

### 3. Verify Ollama + Qwen
```bash
ollama list
# Should show qwen model
ollama run qwen
# Test it works
```

### 4. Get Claude API key (Option B)
- Go to console.anthropic.com
- Create account → API keys → Create key
- Very low cost — pay per use, no subscription needed

---

## 💰 Cost Estimate (Option B — Hybrid)

| Item | Cost |
|---|---|
| n8n (local) | Free |
| Ollama + Qwen (local) | Free |
| Qdrant (local) | Free |
| Claude API per project (50 meetings) | ~$0.50 - $2.00 |
| **Total per project** | **~$1-2** |

---

## ✅ Why This Beats Copilot Studio

| | Copilot Studio | This System |
|---|---|---|
| Handles 50+ meetings | ❌ | ✅ |
| Vector memory / RAG | ❌ | ✅ |
| Conflict detection | ❌ | ✅ |
| Updates existing user stories | ❌ | ✅ |
| Custom AI prompting | ❌ | ✅ |
| Cost at scale | ❌ Expensive | ✅ Nearly free |
| Data privacy | ⚠️ | ✅ 100% local |

---

## 📌 Next Steps

1. **Share your Excel user story template** (column names)
2. **Run `ollama list`** and share exact Qwen version
3. **Confirm n8n is installed** or need help installing
4. **Decide Option A or B** (local only vs hybrid with Claude)
5. **Start Phase 1 build** — I'll generate the n8n flow JSON ready to import

---

*Document generated by Claude — April 2026*
*Designed for Mac Mini 16GB + Ollama + n8n local setup*
