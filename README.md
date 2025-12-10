# LangChain + Structured Data: Multi-Format RAG Pipeline

This project is a follow-on to my RAG work and focuses on using **LangChain** and **OpenAI** to work with structured and semi-structured data across multiple formats:

- Excel (`.xlsx`)
- Word (`.docx`)
- PowerPoint (`.pptx`)
- EPUB (`.epub`)
- PDF (`.pdf`)

The core idea:  
> Turn real-world business documents into a **semantic retrieval layer** using embeddings + FAISS, then answer natural language questions grounded in that data.

---

##  What This Project Does

In the main notebook:

- `notebooks/Langchain_and_Structured_Data.ipynb`

I walk through:

### 1. Excel (Course Reviews)
- Load an Excel file with course reviews using `UnstructuredExcelLoader`.
- Split content into chunks with `RecursiveCharacterTextSplitter`.
- Create embeddings with `text-embedding-3-large`.
- Build a FAISS index over the reviews.
- Ask questions like _“Please give me my worst reviews with comments”_ and have the model analyze them.

### 2. Word Documents
- Load a `.docx` file (e.g., the Declaration of Independence) with `UnstructuredWordDocumentLoader`.
- Create a FAISS-backed vector store.
- Ask questions like _“Tell me the 3 main points of the document.”_

### 3. PowerPoint
- Load a pitch deck with `UnstructuredPowerPointLoader`.
- Build a vector index over the slides.
- Ask questions like _“What is this company’s competitive advantage?”_

### 4. EPUB
- Load an EPUB (e.g., _Alice’s Adventures in Wonderland_) with `UnstructuredEPubLoader`.
- Build embeddings and FAISS index.
- Ask questions about story themes and content.

### 5. PDF
- Load a PDF (e.g., a recipe collection) using `UnstructuredPDFLoader` and supporting libs (`pymupdf`, `pdfminer.six`, `unstructured_inference`, `tesseract`, `poppler`).
- Build a retrieval index.
- Ask for unusual recipes or impressive dishes.

Across all formats, the pattern is the same:

1. **Load** → `Unstructured*Loader`
2. **Chunk** → `RecursiveCharacterTextSplitter`
3. **Embed** → `OpenAIEmbeddings`
4. **Index** → `FAISS.from_documents`
5. **Ask** → a small `ask()` function that:
   - retrieves top-k chunks
   - builds a prompt with context
   - calls `ChatOpenAI` (e.g., `gpt-4o-mini`)
   - returns a grounded answer

---

## Key Concepts Demonstrated

- Using **LangChain loaders** for different document types.
- Building **embeddings + FAISS** vector stores across formats.
- Implementing a simple, reusable **RAG helper function**:

  ```python
  def ask(df, query, k):
      docs_faiss = df.similarity_search_with_score(query, k=k)
      context_text = "\n\n".join([doc.page_content for doc, _score in docs_faiss])
      prompt = f"""
      based on this context {context_text}
      answer the question {query}
      if you don't know the answer just say that you don't know
      """
      model = ChatOpenAI(
          openai_api_key=api_key,
          model="gpt-4o-mini",
          temperature=0,
      )
      response_text = model.invoke(prompt)
      return response_text
