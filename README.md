# Sage – Agentic AI Research Assistant

Sage is an agentic, RAG-based AI research assistant designed to answer context-aware queries over long-form documents.  
It enables efficient document understanding by combining modern retrieval techniques with scalable backend services and multimodal output.

This project was developed as a group project, and this repository represents a maintained copy for portfolio and further development purposes.

---

## Key Features

- Retrieval-Augmented Generation (RAG) for accurate, context-aware answers over large documents  
- Vector-based retrieval using document extraction, chunking, and embeddings  
- Async FastAPI microservices for scalable and high-performance APIs  
- Secure authentication using JWT and Argon2 password hashing  
- Multimodal responses combining text and speech using Coqui XTTS  

---

## System Architecture

- Documents are extracted, cleaned, and chunked for semantic indexing  
- Chunks are embedded and stored in a vector database  
- Relevant context is retrieved using semantic search  
- Responses are generated using an LLM (Gemini API) with retrieved context  
- Optional speech output is generated using Coqui XTTS  

---

## Tech Stack

- Backend: FastAPI, MongoDB  
- Frontend: React  
- AI / ML: RAG, Vector Database, Gemini API  
- Multimodal: Coqui XTTS  
- Security: JWT, Argon2  

---

## Team Contributions

- **Rohan Verma**  
  - Initial project setup and core architecture  
  - Backend foundations and AI pipeline integration  

- **Raman Garg**  
  - Document extraction and chunking pipeline  
  - Integration of Coqui XTTS for speech-based responses  
  - Feature development, refactoring, and documentation  

---


## License

This project is intended for educational and research use.
