# TraceIQ: Intelligent Criminal Identification System - Project Summary

## 1. Project Overview
TraceIQ is a comprehensive, full-stack Intelligent Criminal Identification System designed for law enforcement. It provides a centralized criminal database and a deep-learning-based Facial Recognition (FR) engine. The system allows officers to digitize criminal records, upload mugshots, and perform real-time "One-Shot" facial identification to match suspects against the database.

---

## 2. AI Architecture & Model Training

### 2.1 Pre-processing Pipeline
Before any face is identified or trained, it goes through a standard preprocessing pipeline:
1. **Face Detection:** MTCNN (Multi-task Cascaded Convolutional Networks) or RetinaFace is used to locate faces and key landmarks (eyes, nose, mouth).
2. **Alignment:** Similarity transformation is applied to standardize the face geometry (aligning eyes horizontally).
3. **Normalization:** The image is cropped and pixel values are scaled to a standard range.

### 2.2 Model Training (TraceNet)
The project includes a custom training pipeline for a proprietary model named **TraceNet**.
- **Dataset:** Labeled Faces in the Wild (LFW).
- **Architecture:** A ResNet-50 inspired Convolutional Neural Network (CNN).
- **Loss Function:** **ArcFace** (Additive Angular Margin Loss), which heavily penalizes intra-class variance and maximizes inter-class variance, making it ideal for face recognition.
- **Output:** A 512-dimensional vector embedding representing the unique features of a face.
- **Framework:** PyTorch.

### 2.3 Benchmark Governance & Model Selection
Rather than locking into a single model, the project employs a strict **Benchmark Governance** strategy. 
- The custom `TraceNet` is continuously benchmarked against industry standards like **Inception-ResNet V1 (trained on VGGFace2 via FaceNet)**.
- Currently, FaceNet outperforms TraceNet v1, so model rollouts are gated by automated benchmark scripts (`build_pair_benchmark.py`, `generate_threshold_report.py`). Model updates are only deployed if they pass strict threshold reviews (False Acceptance Rate < 0.001%).

---

## 3. Backend Architecture

The backend is a high-performance RESTful API responsible for processing images, managing criminal profiles, and executing vector similarity searches.

### Tech Stack
- **Framework:** Python 3.11+, FastAPI (async, high throughput), Uvicorn.
- **Database:** PostgreSQL.
- **Vector Search:** `pgvector` extension for PostgreSQL is used to store the 512-dimensional facial embeddings and perform fast Approximate Nearest Neighbor (ANN) searches (using HNSW or Cosine Similarity).
- **ORM & Migrations:** SQLModel (wrapper around SQLAlchemy) and Alembic.
- **AI/ML Libraries:** PyTorch, Facenet-PyTorch, OpenCV, Scikit-learn.
- **Authentication:** JWT (JSON Web Tokens) with Argon2id password hashing.

### Key Workflows
- **Profile Creation:** When a new criminal record is created, any uploaded mugshots are asynchronously processed. The face is detected, aligned, passed through the embedding model, and the resulting 512D vector is stored in the database alongside the profile.
- **Identification Search (1:N):** When an officer uploads a query image, the backend extracts its 512D vector and queries PostgreSQL using `pgvector` to find the closest matching embeddings based on a tuned distance threshold.

---

## 4. Frontend Architecture

The frontend is a modern Single Page Application (SPA) providing a web-based command dashboard for Investigating Officers and Data Entry Clerks.

### Tech Stack
- **Framework:** React 19, TypeScript, Vite.
- **Styling:** TailwindCSS, Radix UI (headless accessible components), Lucide React (icons).
- **State Management:** Zustand (global state), React Query (`@tanstack/react-query` for asynchronous server state and caching).
- **Routing:** React Router DOM.
- **Forms & Validation:** React Hook Form coupled with Zod for strict schema validation.

### UI/UX Flow
- **Dashboard:** Provides a command center with recent alerts, case statistics, and quick actions.
- **Data Entry:** Complex forms built with React Hook Form for entering detailed suspect demographics, physical features, and offense histories.
- **Real-time Identification:** An interface for uploading images or utilizing a camera to instantly query the backend and display matching suspect profiles with confidence scores.

---

## 5. Deployment & DevOps
- **Containerization:** Both the frontend and backend are containerized using Docker.
- **Orchestration:** `docker-compose` is used to spin up the API, the PostgreSQL database (with `pgvector` enabled), and the Nginx-served frontend.
- **Scalability:** The stateless API architecture allows for horizontal scaling behind a load balancer, critical for handling multiple concurrent image processing requests from field officers.
