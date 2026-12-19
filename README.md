# 🚀 OWNIT — Make Your GitHub Projects Stand Out

**Find the GitHub repos a recruiter will skip, and fix them.**

OWNIT helps freshers identify GitHub repositories that look like copied tutorials and turn them into projects that demonstrate genuine skills, originality, and problem-solving.

🌐 [Live Application](https://ownit-xi.vercel.app/) · 📚 [API Documentation](https://ownit-api-jomw.onrender.com/docs) · 💻 [Frontend Repository](https://github.com/ankit071105/ownit-frontend)

---

## 🎯 The Problem

Most fresher GitHub profiles look the same: a Netflix clone, a to-do app, a weather app, all with the default Create React App README and pushed in one or two commits.

Recruiters skim pinned repositories in seconds, so even a project that a student genuinely understands can get dismissed as "just a tutorial".

Existing tools often provide general GitHub profile scores or generate interview questions. But they don't answer the specific question a fresher has before applying:

**Which of my repositories look copied, why do they look that way, and what should I change?**

That's the problem OWNIT aims to solve.

---

## ✨ What OWNIT Does

1. **GitHub Repository Analysis:** Enter a GitHub username and scan up to 12 recent public repositories.
2. **Originality Scoring:** Each repository receives an originality score from 0 to 100 using explainable, rule-based logic. No AI is involved in calculating the score.
3. **Transparent Score Breakdown:** Every triggered rule is displayed with its corresponding points.
4. **AI-Powered Improvement Plan:** On request, OWNIT sends a repository's evidence to Groq and generates a personalized improvement plan.
5. **Feature Suggestions:** Get three practical feature ideas that can make a project more useful and distinctive.
6. **README Improvement:** Get suggestions for a better project name, description, topics, and README introduction.
7. **Interview Preparation:** Receive a short interview answer explaining the project and its implementation.

---

## 🧠 What I Built and Why

OWNIT combines deterministic analysis with generative AI. The core originality score does not depend on an LLM, making it explainable and consistent.

| Component | Implementation | Why |
|---|---|---|
| `scoring.py` | Rule-based scoring | Deterministic, free, and every point can be explained |
| `minhash.py` | MinHash implemented from scratch | Detects starter-template READMEs without embeddings or an AI model |
| `catalog.py` | Hand-built catalog of 40+ tutorial project ideas and starter file sets | Provides reference data for tutorial-pattern detection |
| `llm.py` | HTTP integration with Groq using JSON output | Used only for improvement plans |
| `main.py` | Async GitHub API calls, concurrency of 4, and TTL caching | Helps manage GitHub rate limits and makes repeated scans faster |

Repositories are sorted from weakest to strongest so users can focus on the projects that need the most improvement.

---

## 📊 How the Originality Score Works

Every repository starts with a score of **100**.

OWNIT applies positive and negative points based on repository characteristics.

### Negative Signals

| Signal | Points |
|---|---:|
| Repository is a fork | -45 |
| Name exactly matches a tutorial project (e.g., `netflix-clone`) | -30 |
| README matches a starter template (MinHash ≥ 0.35) | -20 |
| No README | -15 |
| 60% or more files are untouched starter files | -15 |
| 3 commits or fewer | -15 |
| Close to a tutorial idea, but with additional words in the name | -12 |
| README credits a tutorial or course | -10 |
| All commits happened on a single day | -8 |
| README contains fewer than 40 words | -8 |

### Positive Signals

| Signal | Points |
|---|---:|
| Commits spread over 10+ days | +10 |
| README explains the problem and design decisions (120+ words) | +10 |
| 40+ files | +5 |

### Understanding Your Score

| Score | Interpretation |
|---|---|
| 70–100 | Reads as yours |
| 40–69 | Partly yours |
| Below 40 | Reads like a tutorial |

**Important:** The score is an explainable heuristic, not a definitive judgment of whether a project is copied or original.

---

## 🤖 AI-Powered "Make It Yours" Plan

OWNIT uses Groq to generate an improvement plan for an individual repository.

The AI receives repository evidence and produces:

- Three practical features that solve real problems.
- A better project name.
- An improved repository description.
- Relevant GitHub topics.
- A stronger README opening.
- A short interview answer to help explain the project confidently.

The AI is used for recommendations, not for calculating originality scores.

This separation keeps the scoring system deterministic while allowing AI to help users improve their projects.

---

## ⚙️ How It Works

```text
             GitHub Username
                    |
                    v
                GitHub API
                    |
                    v
          Fetch Recent Public Repos
                    |
                    v
            Repository Analysis
                    |
          +---------+---------+
          |         |         |
          v         v         v
        Name     README     Commit
      Matching   Analysis   Analysis
          |         |         |
          +---------+---------+
                    |
                    v
           Rule-Based Scoring
                    |
                    v
          Originality Score
                    |
                    v
         Sort Weakest Repos First
                    |
                    v
          Select a Repository
                    |
                    v
             Groq AI Analysis
                    |
                    v
          "Make It Yours" Plan
```

---

## 🔌 API Documentation

**Base URL:** `https://ownit-api-jomw.onrender.com`

**Interactive API Documentation:** [Swagger UI](https://ownit-api-jomw.onrender.com/docs)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Returns server status and whether API keys are configured |
| `GET` | `/api/scan/{username}` | Scans a GitHub username and returns repository scores |
| `POST` | `/api/plan` | Generates an AI-powered improvement plan for a selected repository |

### Example Request — Generate an Improvement Plan

**Endpoint:**

```http
POST /api/plan
```

**Request Body:**

```json
{
  "username": "github_username",
  "repo": "repository_name"
}
```

The endpoint returns an AI-generated plan for improving the selected repository.

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Backend | Python, FastAPI |
| Frontend | React / Next.js |
| AI Integration | Groq API |
| AI Model | Groq-hosted LLM |
| Repository Data | GitHub REST API |
| Similarity Detection | MinHash |
| Scoring Engine | Custom rule-based Python logic |
| Caching | TTL-based in-memory cache |
| API Communication | Asynchronous HTTP requests |
| Backend Deployment | Render |
| Frontend Deployment | Vercel |

---

## 🚀 Run Locally

### Prerequisites

- Python 3.11
- Git
- GitHub Personal Access Token (optional for public repository access, but useful for higher API rate limits)
- Groq API Key

### 1. Clone the Backend Repository

Clone the backend repository containing the FastAPI application.

### 2. Create a Virtual Environment

**macOS / Linux**

```bash
python3.11 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell)**

```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file using the example configuration:

```bash
cp .env.example .env
```

Add your credentials:

```env
GITHUB_TOKEN=your_github_token
GROQ_API_KEY=your_groq_api_key
```

The GitHub token only needs public repository read access for the described functionality.

Get your Groq API key from the [Groq Console](https://console.groq.com/keys).

### 5. Start the Backend

```bash
python -m uvicorn app.main:app --reload --port 8000 --env-file .env
```

### 6. Run Tests

```bash
pytest
```

### 7. Access the API

Open:

```text
http://127.0.0.1:8000/docs
```

---

## 🌐 Live Deployment

OWNIT is deployed using Vercel and Render.

| Component | Platform | Link |
|---|---|---|
| Live Application | Vercel | [Open OWNIT](https://ownit-xi.vercel.app/) |
| Backend API | Render | [Open API](https://ownit-api-jomw.onrender.com/) |
| API Documentation | Render | [Swagger UI](https://ownit-api-jomw.onrender.com/docs) |
| Frontend Source Code | GitHub | [ownit-frontend](https://github.com/ankit071105/ownit-frontend) |

---

## ⚠️ Known Limitations

- **Name Matching:** A genuine project can be flagged if it shares a common name with a tutorial project.
- **Starter README Detection:** MinHash fingerprints use short paraphrases of starter templates rather than complete template repositories.
- **Commit Analysis:** Only the repository owner's commits are counted, and only the latest 100 commits are considered.
- **In-Memory Cache:** The cache resets whenever the free Render instance restarts.
- **Public Repositories:** The current implementation focuses on public repositories and cannot assess private projects.

---

## 🔮 Future Improvements

- [ ] Compare repository code against real tutorial repositories, including popular Netflix clone projects on GitHub.
- [ ] Add GitHub OAuth authentication.
- [ ] Introduce a one-click pull request that adds an improved README.
- [ ] Store repository scans in PostgreSQL.
- [ ] Track originality scores over time to show project improvement.
- [ ] Expand the tutorial project catalog and starter-template detection.

---

## 🎯 Project Objective

OWNIT aims to help students and freshers build stronger GitHub portfolios by focusing on what actually matters:

- Understanding the projects they build.
- Demonstrating original problem-solving.
- Writing meaningful documentation.
- Making technical decisions they can explain.
- Presenting their work confidently in interviews.

**The goal isn't just to make a GitHub profile look better. It's to help developers build projects they can genuinely call their own.**

---

## 👨‍💻 Author

**Himanshu Sinha**

Computer Science Engineering | AI & Full-Stack Development

- GitHub: [@ihimanshusinha](https://github.com/ihimanshusinha)

---

<p align="center">
  <strong>OWNIT — Build it. Understand it. Own it.</strong>
</p>
