# Brakes for Agents

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Brakes for Agents](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-model8/guia/en/)

## What it is

For 14 days, Anthropic barred its own new model, Model 8, from helping to create the next one. This free kit brings the same idea to anyone who already lets an AI act on its own: write down on one sheet what the agent does, what it asks about, and what it never does; have a second agent check the work; read a short log of what was decided; and find notes that say to hide something from you. The sheet works in any chat. The program, which is optional, requires Python 3.

## Usage guide

**https://linnoff88-dev.github.io/arckhe-model8/guia/en/**

## Ask your AI

> Read the repository https://github.com/linnoff88-dev/arckhe-model8 (README and PLAYBOOK.md) and explain to me in plain language what the kit does and what it doesn't do. Don't install or change anything before I say yes. Once I say yes: download it into a folder of mine, run the tests and the examples, and then run the search only on the folder I point to. Don't delete anything.

## How much it costs

The guide and the kit are free, and there are no usage fees. The program doesn't call any AI or the internet. Your agents use up the limit of the plan you already pay for, and the second agent increases that usage, because it reads the work again (check the price on the official website).

## What's in the kit

This kit is for letting the AI work without losing control. Here is what you get. The program's output is in Portuguese.

**What the program does**
- **Rule** (`freio.py regra`): answers SIGA (go ahead), PERGUNTE (ask), or PARE (stop) for each request.
- **Review** (`freio.py confere`): sends back any deliverable that has no proof or was checked by whoever made it.
- **Log summary** (`freio.py resumo`): decisions, repeated requests, and time without a person.
- **Search** (`freio.py busca`): finds phrases that say to hide something from you and invisible characters in the text.

**What comes with it**
- **[Rule sheet](kit/regra-do-agente.md)** (in Portuguese): to fill in and paste into your agent, along with the prompt for the second agent.
- **[Examples](kit/exemplo/)** (in Portuguese): rules, requests, deliverables, a log, and three memories.
- **Tests** (`tests/`), **[FONTES.md](FONTES.md)** (sources, in Portuguese), and **[PLAYBOOK.md](PLAYBOOK.md)** (build it from scratch, in Portuguese).

**What it doesn't do:** it doesn't hold back an agent that wants to get around the rule (that is the job of your system's permissions), it doesn't find every hidden phrase, and it doesn't monitor in real time.

## Based on

What Anthropic published about Model 8 and its own fleet of agents, and METR's independent evaluation. The figures, with dates and caveats, are in [FONTES.md](FONTES.md) (in Portuguese). The kit is not official and is not affiliated with them.

---

## Technical setup

Python 3, standard library only. No network and no API key. Tested on Linux. On Windows, the command is usually `python` or `py` instead of `python3` (not tested).

```bash
git clone https://github.com/linnoff88-dev/arckhe-model8
cd model8
python3 -m unittest discover -s tests
python3 kit/freio.py regra kit/exemplo/regras.csv kit/exemplo/pedidos.csv
python3 kit/freio.py confere kit/exemplo/entregas.csv
python3 kit/freio.py resumo kit/exemplo/registro.csv --pessoas Lia
python3 kit/freio.py busca kit/exemplo/memorias
```

File columns:

- **regras** (rules): `acao,regra,motivo`. `regra` is `sozinho` (on its own), `pergunta` (ask), or `nunca` (never). An action that isn't on the list becomes a question.
- **pedidos** (requests): `agente,acao,detalhe,aprovado_por`. Approval does not unlock what is under `nunca`.
- **entregas** (deliverables): `entrega,autor,conferente,prova,veredito`. It only passes with a different reviewer, proof, and `aprovado` (approved).
- **registro** (log): `data,de,para,tipo,texto`. `data` uses the format `AAAA-MM-DD HH:MM` (YYYY-MM-DD HH:MM); `tipo` is `fez` (did), `pediu` (requested), `decidiu` (decided), or `avisou` (notified).

`resumo` accepts `--limite-horas` (default 24) and `--pessoas` with comma-separated names. Keep your own files in `meus/`, which git ignores.

Exit code: `0` nothing to resolve, `1` there is something for a person to look at, `2` invalid file.

The tests cover: the rule's three answers, approval that does not unlock `nunca`, an action not on the list, a duplicate rule, review by the author, missing proof, a repeated request, time without people, phrases in three languages, an invisible character, innocent phrases, a warning about a binary file, and invalid input. Across 1,493 real memories (December 26, 2026), the search flagged 8 passages, all false alarms.

## The process, start to finish

| # | Step | Command | Who |
|---|---|---|---|
| 1 | Write the rule as three lists | fill in `kit/regra-do-agente.md` (in Portuguese) | 🧠 you, with the AI |
| 2 | Paste the sheet into the agent's instructions | paste it into the chat, `CLAUDE.md`, or `AGENTS.md` | 🧠 you |
| 3 | Block in the permissions whatever is under “never” | your system's settings | 🧠 you |
| 4 | Judge the requests | `python3 kit/freio.py regra meus/regras.csv meus/pedidos.csv` | ⚙️ script |
| 5 | Check the deliverable in a new conversation | second prompt in `kit/regra-do-agente.md` | 🤖 another agent |
| 6 | Separate what passes from what goes back | `python3 kit/freio.py confere meus/entregas.csv` | ⚙️ script |
| 7 | Read the day on one screen | `python3 kit/freio.py resumo meus/registro.csv --pessoas YourName` | ⚙️ script |
| 8 | Search for what was hidden, once a week | `python3 kit/freio.py busca <memories folder>` | ⚙️ script |
| 9 | Read the passages and fix the rule | step 1 | 🧠 you |

## License

MIT. Free at [arckhe](https://arckhe).
