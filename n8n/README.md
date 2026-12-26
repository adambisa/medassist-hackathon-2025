# n8n workflows (rebuilt in 2026)

The hackathon workflows ran on n8n Cloud and are lost. These two are new. They were rebuilt in December 2026 from the requests and answers that `fe/` and `be/` still expect. The prompts and the model are not the originals. The chat prompt is based on the one in `be/agent_with_memory.py`.

| File | Webhook | Gets | Returns |
| --- | --- | --- | --- |
| `chat.json` | `/webhook/75d8685b-a80d-4624-8c80-311c271db8cb` | `prompt`, `session_id` | `output`, and `source_file` when the answer names a department that was found |
| `ranking.json` | `/webhook/ranker-oddeleni` | `query`, `hits` | `order`: the hit numbers, best first |

- **Chat:** an AI agent with conversation memory. It looks up processes through `POST /search` in `be/`, then answers in Czech.
- **Ranking:** a model puts the search results in order. A check drops any number that was not in the request. `be/advanced_search.py` calls it for departments, then for processes.

## Run it

You need Docker and [Ollama](https://ollama.com) with `qwen2.5:7b`.

```bash
docker run --rm -p 127.0.0.1:5678:5678 -v medassist-n8n:/home/node/.n8n docker.n8n.io/n8nio/n8n:2.50.20
```

1. Open http://localhost:5678 and import both files.
2. In each workflow, open **Ollama model** and create a credential with the address `http://host.docker.internal:11434`.
3. Publish both workflows.
4. Start the service in `be/` on port 8000. To use another address, change it in the **search_processes** node.

The webhooks have no login, so keep them on your own machine.

## Tested

In n8n 2.50.20 with `qwen2.5:7b`: questions, a follow-up question, an off-topic question, and the ranking calls from `be/advanced_search.py`. The search service was a stand-in that did keyword search over the hackathon data, which is not in this repo, because the InterSystems IRIS database was not set up. The full app has not been run end to end.
