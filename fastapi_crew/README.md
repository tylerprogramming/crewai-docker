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

To kickstart your crew of AI agents and begin task execution, run this from the root folder of your project:

```bash
$ crewai run
```

This command initializes the fastapi_crew Crew, assembling the agents and assigning them tasks as defined in your configuration.

This example, unmodified, will run the create a `report.md` file with the output of a research on LLMs in the root folder.

## Understanding Your Crew

The fastapi_crew Crew is composed of multiple AI agents, each with unique roles, goals, and tools. These agents collaborate on a series of tasks, defined in `config/tasks.yaml`, leveraging their collective skills to achieve complex objectives. The `config/agents.yaml` file outlines the capabilities and configurations of each agent in your crew.

## Support

For support, questions, or feedback regarding the FastapiCrew Crew or crewAI.
- Visit our [documentation](https://docs.crewai.com)
- Reach out to us through our [GitHub repository](https://github.com/joaomdmoura/crewai)
- [Join our Discord](https://discord.com/invite/X4JWnZnxPb)
- [Chat with our docs](https://chatg.pt/DWjSBZn)

Let's create wonders together with the power and simplicity of crewAI.
