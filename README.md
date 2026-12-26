# MedAssist (Hack jak Brno 2025)

An AI assistant for hospital staff. You ask a question in plain language, such as who handles an attendance report, and it finds the department and process that deal with it.

Built by a team for the MedAssist challenge at Hack jak Brno, 28 to 30 November 2025, at the Faculty of Medicine, Masaryk University.

| Folder | What it is | Commits in the original repo |
| --- | --- | --- |
| `fe/` | Chat app: Nuxt, Supabase login, text-to-speech, Czech and English | [filipcodes](https://github.com/filipcodes) |
| `be/` | Search service: FastAPI, sentence embeddings, InterSystems IRIS vector database | [Jakkap](https://github.com/Jakkap) |
| `data/` | Data cleaning scripts | [Igor-Lacko](https://github.com/Igor-Lacko) |
| `n8n/` | Chat and ranking workflows, [rebuilt in 2026](n8n/README.md) | None. The originals ran on n8n Cloud and are lost |

[Adam Bisa](https://github.com/adambisa) built the original n8n chat agent at the hackathon.

## How it fits together

1. The chat app sends a question to the n8n chat workflow.
2. The workflow's agent looks up matching processes in the search service.
3. It answers in Czech and names the source file.

The search service can also rank its results through a second n8n workflow.

## About this copy

This is a public copy of the team's code from [Jan-Slota-Foundation](https://github.com/Jan-Slota-Foundation), without its commit history. Changes from the original:

- The hospital's data is removed, along with test output that quoted it. The search service needs CSV files with the columns `oddeleni`, `proces`, `popis_procesu`, `vazba_na_org_rad`, `email` and `telephone_number`. The tests need a `testinput.csv` that is not here either.
- The example questions are new.
- The n8n addresses point to a local n8n. The CSV folder and the Google Cloud project are now environment variables.

The full app has not been run from this copy.

## Licence

No licence. The code belongs to the people who wrote it.
