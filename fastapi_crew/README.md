# FastapiCrew Crew

Welcome to the FastapiCrew Crew project, powered by [crewAI](https://crewai.com). This template is designed to help you set up a multi-agent AI system with ease, leveraging the powerful and flexible framework provided by crewAI. Our goal is to enable your agents to collaborate effectively on complex tasks, maximizing their collective intelligence and capabilities.

## Installation

### Commands:
- docker run -d --name crewai-docker -p 5000:5000 --env-file ./fastapi_crew/.env  tylerreedyt/crewai-docker:latest
- docker run -d --name watchtower -v /var/run/docker.sock:/var/run/docker.sock containrrr/watchtower --cleanup  --interval 30 crewai-docker

These are needed as I use watchtower.


Ensure you have Python >=3.10 <=3.13 installed on your system. This project uses [UV](https://docs.astral.sh/uv/) for dependency management and package handling, offering a seamless setup and execution experience.

First, if you haven't already, install uv:

```bash
pip install uv
```

Next, navigate to your project directory and install the dependencies:

(Optional) Lock the dependencies and install them by using the CLI command:
```bash
crewai install
```
### Customizing

**Add both keys to a `.env` file:**

```bash
OPENAI_API_KEY=your-openai-key        # both agents use gpt-5.4-mini (config/agents.yaml)
FIRECRAWL_API_KEY=your-firecrawl-key  # read by the map and scrape tools in src/fastapi_crew/tools/
```

Put it in the repo root (next to `main.py`), as the root README says; the `load_dotenv()` calls in `crew.py` and `main.py` search upward from `src/fastapi_crew/` and find it there. For Docker, pass the same file with `--env-file`.

- Modify `src/fastapi_crew/config/agents.yaml` to define your agents
- Modify `src/fastapi_crew/config/tasks.yaml` to define your tasks
- Modify `src/fastapi_crew/crew.py` to add your own logic, tools and specific args
- Modify `src/fastapi_crew/main.py` to add custom inputs for your agents and tasks

## Running the Project

`crewai run` does not work for this crew. It runs `uv run run_crew`, which calls `fastapi_crew.main:run`, and `run(site)` needs the site to map, so the script stops with a `TypeError`.

The crew is driven by the FastAPI app in the repo root. Start it as the root README describes (`docker run ...` or `uvicorn main:app --port 5000`), then:

```bash
curl -X POST http://localhost:5000/map
```

`POST /map` calls `run("https://docs.crewai.com")`. To try the crew on another site without the API, run this from the repo root (same import path `main.py` uses):

```bash
python -c "from fastapi_crew.src.fastapi_crew.main import run; run('https://example.com')"
```

The researcher maps the site with Firecrawl and scrapes a few of the pages it finds; the reporting analyst turns that into `report.md`, written to the folder you started from.

## Understanding Your Crew

Two agents run in sequence (`config/agents.yaml`, `config/tasks.yaml`), both on `gpt-5.4-mini`:

- `researcher` with the Firecrawl site mapper (`tools/custom_tool.py`) and scraper (`tools/firecrawl_scrape.py`): `research_task` maps `{site}` and scrapes the URLs.
- `reporting_analyst`: `reporting_task` expands the scraped content into a markdown report (`output_file='report.md'` in `crew.py`).

## Support

For support, questions, or feedback regarding the FastapiCrew Crew or crewAI.
- Visit our [documentation](https://docs.crewai.com)
- Reach out to us through our [GitHub repository](https://github.com/joaomdmoura/crewai)
- [Join our Discord](https://discord.com/invite/X4JWnZnxPb)
- [Chat with our docs](https://chatg.pt/DWjSBZn)

Let's create wonders together with the power and simplicity of crewAI.
