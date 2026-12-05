# Project contributions and upstream credits

MATSim Melbourne is a personal integration project. The simulation engine, input-generation tools and pretrained language model are upstream components. Implementation, tests and documentation for this project were developed with AI assistance.

| Part | Source or project work |
| --- | --- |
| Traffic simulation | The upstream MATSim Java engine runs the scenarios. The vendored Melbourne R workflows generate the network and synthetic population. |
| Local workflow | The Python CLI and FastAPI service prepare inputs, record configurations and hashes, launch jobs and retain outputs under a run ID. |
| Analysis | The DuckDB importer and ten SQL queries compare matched trips, route costs and link usage. The interface shows comparisons by seed and scenario. |
| Query assistant | A local Ollama adapter uses pretrained Qwen3 to select a read-only tool. The application validates its plan, computes the values and attaches source identifiers. |
| Interface | The browser supports scenario editing, result selection and a Three.js replay of the synthetic trips. |

Network and demand source licences are retained in [vendor/network/LICENSE](../vendor/network/LICENSE) and [vendor/demand/LICENSE](../vendor/demand/LICENSE). OpenStreetMap contributors supply map data. The [data preparation guide](DATA_PREPARATION.md) and [third-party notices](../THIRD_PARTY_NOTICES.md) identify additional input sources, dependencies and their terms. The October distribution granted no new top-level reuse licence.

The [October release record](PUBLIC_RELEASE.md) identifies the source snapshot assembled after the Mac-to-Windows migration and the hashes used for its evaluation. The internal question set and the baseline were developed within this project. The archived model responses, corrections and outcomes are available in the [evaluation records](../portfolio/evidence/ai/).
