# SelfLearning

My notes from university, Coursera and online study, including handwritten notes.

## How to add a note
1. Drop anything (PDF, photo, rough text) into [`_inbox/`](_inbox/).
2. To write one yourself, copy [`_templates/note.md`](_templates/note.md) into a topic folder.
3. Name it in `lowercase-with-hyphens.md` and add it to the index below.

Filing rules are in [`AGENTS.md`](AGENTS.md).

## Index

### AI
| Area | Notes |
|---|---|
| LLM internals | [KV cache](AI/kv-cache.md) · [Mixture of experts](AI/mixture-of-experts.md) · [Quantization](AI/quantization.md) |
| Serving | [vLLM](AI/vllm.md) · [vLLM performance](AI/vllm-performance.md) |
| Applications | [AI engineer role](AI/ai-engineer.md) · [Knowledge graphs](AI/knowledge-graph.md) · [PDF extraction](AI/pdf-extraction.md) · [Prompt injection](AI/prompt-injection.md) |
| Machine learning | [CNN](AI/cnn.md) · [Tree learning](AI/tree-learning.md) |

### Java
[JVM](Java/jvm.md) · [Data types](Java/data-types.md) · [Data conversion](Java/data-conversion.md) · [Integer cache](Java/integer-cache.md) · [Operations](Java/operations.md) · [Javadoc](Java/javadoc.md)

### Systems
- [Networking intro](Network/intro.md) ([RTT plot script](Network/scripts/plot_rtt.py))
- [OS/161](Operating_System/os161.md)
- [Docker](Backend/docker.md)

### Projects
- [Buy the dip evaluation](Projects/Buy_the_dip/README.md)
- [QQQ LEAPS call strategy](Projects/LEAPS_Call/README.md)

## Layout
```
SelfLearning/
├── _inbox/        unsorted material
├── _templates/    note template
├── AI/  Backend/  Java/  Network/  Operating_System/
│   └── handwritten/   PDFs, added per topic when needed
└── Projects/
```
