# Melbourne road closures and detours

Would adding a bypass recover the time lost to a road closure? In this Melbourne CBD simulation, closing the road added **7.53 seconds per car trip**. Adding the bypass to the closed network increased the mean by a further **0.098 seconds**. In each run, only **6 of 934 car trips** were observed traversing a complete segment of the new road.

[Explore the nine runs](https://matsim-melbourne-p2.blueheron8.chatgpt.site) · [Read the two-page analysis](portfolio/reports/MATSim-detour-analysis.pdf) · [中文说明](README.zh-CN.md)

## How the comparison works

The original network, closure and closure-with-bypass scenarios each use the same 1,037 synthetic travellers and their activity plans. Three seeds across three scenarios give nine runs and 32,607 trip records. Each traveller can appear in several runs. These results describe the simulated network and demand.

To see why the bypass result is so small, start with the [trip and link counts](sql/queries/07_detour_usage.sql). A driver can cross several new links on a single trip, so the query counts trips and link traversals separately. The [route comparison](sql/queries/09_route_diagnostics.sql) shows that the fastest free-flow path between the bypass endpoints still used the existing network. The [aggregate exports](portfolio/evidence/sql/) include the results for each seed and their source hashes.

## Query the published results

With Python 3.10 or later, run the following from the repository root. This example reads the published aggregate snapshot and runs without a model or a new simulation.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt -r requirements-analytics.txt
python -m scripts.assistant 'alternative minus closure mean car travel time in seconds' --engine deterministic
```

The result is about **+0.098 s**. The response identifies the runs used in the comparison. To explore the same results in a browser, run `python -m wrapper.server --no-browser` and open `http://127.0.0.1:8000/assistant`.

An optional local Qwen3 model translates a question into a read-only query plan. SQL and Python compute the values. The public showcase displays recorded examples. See the [assistant setup and routing](docs/AI_ASSISTANT.md) for live local inference. The [October evaluation](docs/AI_EVALUATION.md) and its saved scores apply to the [published October revision](https://github.com/kangshuming0111-ctrl/matsim-melbourne-pipeline-demo/tree/680ac4a3c49d0f65fa9bd90414467feaf2888986).

## Run a new scenario

Use the [data preparation guide](docs/DATA_PREPARATION.md) and [local run guide](docs/RUNNING.md) to assemble inputs and run MATSim with Docker. For local development, run `python -m unittest discover -s tests -v`. See [project contributions and upstream credits](docs/CONTRIBUTIONS.md) for the integration work, [how the work was divided](docs/AI-WORKFLOW.md) and source licences.
