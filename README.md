# ECE Learning Advisor

**University of Arizona ECE 425/525 · Team P07 · Fall 2026**

Jose Salinas Meza, Andrew Song, and Julio Luzania

ECE Learning Advisor teaches how retrieval works by connecting interactive ranking lessons to source-linked course and career exploration. Change a question, compare the ranking, and open the evidence behind a result before carrying that same question into Advisor.

[Open the live application](https://ece-learning-advisor-p07.streamlit.app/)

**Demo video** will be linked here after the recording is published.

![Advisor inspector showing topic and Gemini cosine ranks and scores for seven course and resource overviews.](docs/final/figures/advisor-gemini-comparison.png)

The Advisor inspector compares topic counts with Gemini embeddings for the same question and evidence. This screenshot is from the November 19 rehearsal. [Figure notes](docs/final/FIGURES.md#figure-6-advisor-comparison-with-live-gemini)

## Quick start

1. Open **Beginner** to see how a question leads to evidence.
2. In **Intermediate**, select **Program a sensor** and inspect how the topic counts affect the rank.
3. In **Advanced**, compare the sensor preset with “How do I train a neural network for image classification in Python?” and select ECE425 as the expected record.
4. Select **Use this question in Advisor**. Choose AI / Machine Learning, enable **Generate AI explanations**, select Hybrid, and update the roadmap. Open the inspector to compare the representations and review source evidence. [Demo walkthrough](docs/final/DEMO_RUNBOOK.md)

## Run locally

Use Python 3.12. The commands below clone the branch that backs the deployed app and install its pinned runtime dependencies.

### macOS and Linux

```bash
git clone --branch submission-polish https://github.com/JSM-Shinkiro/ece-learning-advisor.git
cd ece-learning-advisor
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python scripts/serve.py --address 127.0.0.1
```

### Windows PowerShell

```powershell
git clone --branch submission-polish https://github.com/JSM-Shinkiro/ece-learning-advisor.git
cd ece-learning-advisor
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe scripts\serve.py --address 127.0.0.1
```

Open `http://127.0.0.1:8501`. The lessons and source-linked roadmap work with bundled data and local ranking. Set `ECE_REFRESH_SOURCES=false` to keep source checks offline.

## Enable live RAG

Copy `.env.example` to `.env` and set `GEMINI_API_KEY` for local use. In Advisor, enable **Generate AI explanations** and choose Hybrid or Semantic as appropriate for the comparison. The app checks returned statement IDs against the selected evidence, then displays the approved text and citations. [Gemini verification](docs/22_CURRENT_GEMINI_VERIFICATION.md)

## Check runtime before hosting

Run `python scripts/serve.py --check` for the startup checks and `python scripts/check_deployment.py --smoke` for an offline roadmap smoke test. Use the virtual environment’s Python on either platform. [Runtime readiness](docs/27_DEPLOYMENT_READINESS.md)

## Current features

- Three interactive lesson stages with editable questions, ranking views, cosine drill-down, and a two-dimensional projection.
- Source-linked advising across eight career directions and 17 specialization choices. The combined Advisor collection covers 47 courses and 20 learning resources.
- Topic-count and Gemini embedding comparisons, source cards, and a downloadable ranking trace.
- Dated catalog sources, reviewed prerequisite rules that surface unknown status, and optional profile export/import.

### Academic data

The separate browseable directory contains 78 published undergraduate ECE descriptions from the 2026–2027 University of Arizona catalog. Course availability and applicability depend on the catalog edition and the student’s program. [Directory and source verification](docs/55_UNDERGRADUATE_ECE_DIRECTORY.md)

### Opportunities

Browse selected public employer boards on demand. The app displays links and check dates for the retrieved postings. [Opportunity source coverage](docs/23_LIVE_OPPORTUNITIES.md)

## Tests and evaluation

Install `requirements-dev.txt` in the virtual environment for `python -m pytest -q`. The development retrieval benchmark and browser checks use separate test settings. The report distinguishes the authored benchmark, controlled integration checks, and live walkthrough observations. [Verification notes](docs/FINAL_READINESS.md) · [Evidence and runbook](docs/final/README.md)

## Project documents

The accompanying report is *ECE Learning Advisor: An Inspectable RAG System*. The repo also includes the system design, reproducible rehearsals, figure provenance, and earlier development reports. [Documentation index](docs/README.md)

## Acknowledgments

Course descriptions and program evidence come from the University of Arizona catalog. Linked learning resources include the PyTorch Quickstart and CS50. The app uses Streamlit, Plotly, NumPy, Pydantic, and the Google Gen AI SDK with Gemini Embedding 2 and Gemini Flash-Lite. [University of Arizona catalog](https://catalog.arizona.edu/) · [Application dependencies](requirements.txt) · [Course evidence notes](docs/55_UNDERGRADUATE_ECE_DIRECTORY.md)
