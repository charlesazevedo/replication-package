# Replication package: Which Code Smells Do Language Models Detect in PHP Applications? An Experimental Study

Authors omitted for double-blind review. This is the anonymous copy of the package: the authors' names, the addresses of the repositories of this package and of the prior studies, and the routing region recorded with each response were removed; everything else is the same as in the identified package. The original documentation, in Portuguese, is in [README.pt-br.md](README.pt-br.md) and [PROTOCOLO.md](PROTOCOLO.md). The harness documentation (`experimento/README.md`), the code comments, the prompts and the model responses are also in Portuguese, and the directory and file names were kept: `dados` (data), `experimento` (experiment), `exemplos` (examples, the variants), `resultados` (results), `respostas` (responses), `aberto` (open mode), `forcado` (forced mode) and `julgamento` (judgment).

This package gathers what is needed to redo the experiment of the paper:
- the variants of the code smells (CS) and the neutralization applied to them;
- the prompts, the configuration of the models and the execution scripts;
- the raw responses of the models;
- the synonym list, the detection criterion and the manual judgment;
- the results.

The protocol is in [PROTOCOL.md](PROTOCOL.md).

In the experiment, 89 variants of 38 CS, those of the catalog of a systematic literature review, are injected one at a time into PDVLaravel, an open-source Laravel application. Four language models (ChatGPT, Claude, Gemini, and DeepSeek), called by API, analyze each variant in two modes: without the CS catalog in the prompt (open) and with it (forced).

## Contents

| path | contents | license |
|---|---|---|
| `PROTOCOL.md` | goal, research questions, objects, models and access, prompts, procedure, detection criterion, manual judgment and analysis | CC BY 4.0 |
| `dados/cs-experimento.csv` | the 38 CS (C01–C38): name, category, specificity (G generic, W web, P tied to PHP), description and source studies | CC BY 4.0 |
| `dados/sinonimos.csv` | the synonym list of the open mode: 490 names, each with the CS, the origin and the type (specific or broad) | CC BY 4.0 |
| `experimento/exemplos/` | the 89 variants (`Cxx-*/vN/`), with the metadata (`variantes.csv`) and the conventions (`README.md`), copied unchanged from release v1.0 of the package of a prior experimental study (address omitted for the review) and checked by `experimento/exemplos.sha256` | MIT |
| `experimento/neutralizacao.csv` | the audit of the variants: what in them could give the CS or the experiment away to a model, and what was done in each case | CC BY 4.0 |
| `experimento/auditoria/` | the scripts of the audit (`extrair.py`, `tokens.php`) | MIT |
| `experimento/prompts.py` | the prompts and the response schemas of the two modes, and the shuffled order of the catalog | MIT |
| `experimento/modelos.yaml` | the models: id on OpenRouter, snapshot, pinned provider, response format, parameters and prices | MIT |
| `experimento/harness.py`, `entradas.py`, `provedores.py`, `sinonimos.py` | assembly of the inputs, with the neutralization; calls; matching of the names against the synonym list | MIT |
| `experimento/*.sh` | one script per step: checking the access, test with the baseline, pilot, full run and report | MIT |
| `experimento/analisar.py`, `relatorio.py` | the detection criterion and the report of the recorded responses | MIT |
| `experimento/julgamento/` | the manual judgment: the scripts and the page; the cases, the key, the votes of each judge, the disagreements with the consensus and the result | MIT (code), CC BY 4.0 (data) |
| `experimento/resultados/` | the inputs, the raw responses, the environment and the results (below) | CC BY 4.0 |
| `experimento/README.md` | the commands and the options of each script | CC BY 4.0 |

References to items such as "L5", "L8" or "D4" in the comments of the scripts point to the revision plan of the paper, which is not part of the package. `PROTOCOL.md` describes what each decision established.

## Results

In `experimento/resultados/`:

- **`respostas/<Modelo>/<modo>/<entrada>.json`:** one response per model, mode and input (720). Each one stores:
  - what was requested: the model, the route (`provider`), the format, the parameters, the token limit, the hash of the condition (instructions, prompt and schema) and the SHA-256 of the input;
  - what served it: the snapshot (`modelo_servido`) and the provider (`provedor_servido`), OpenRouter's routing metadata and the deviations from the route (`desvios`), if any;
  - the cost: input, output and reasoning tokens, duration and cost charged in US$;
  - the response: the model's JSON in `resposta` or, if it is not valid JSON, the text in `texto_bruto`.
- **`entradas.json`:** the 90 inputs (the baseline and the 89 variants), without the code: the files with the number of lines and the SHA-256, the injected ranges and the neutralization applied.
- **`ambiente.json`:** the versions of Python and of the libraries, the route of each model, the snapshot and the provider that served the responses, the dates of the first and of the last call and the hash of the conditions.
- **`deteccoes-variantes.csv`:** one row per variant, model and mode (712 rows). The columns are:
  - `resultado`: `detectada` (detected) or `nao_detectada` (not detected), and the reason (`motivo`); `automatico` is the result of the criterion alone (`detectada`, `a_julgar`, to be judged, or `nao_detectada`) and `julgamento`, the final vote of the manual judgment, when the case was judged;
  - `citacoes`, `outros_citados`, `outros_do_catalogo`: how many CS the response cites, how many are not the CS of the variant and how many of these are in the catalog;
  - `json_valido`: whether the response came in valid JSON.
- **`deteccoes-cs.csv`:** by CS, model and mode, how many variants were detected (and how many of them by the manual judgment, `pelo_julgamento`) and the result (`todas`, all; `algumas`, some; or `nenhuma`, none).
- **`linha-de-base.csv`:** the CS of the catalog that each model points to in `CaixaController` without injection.
- **`a-julgar.csv`:** the findings that only a broad name links to the CS of the variant, which went to the manual judgment.

The full run went from October 2, 2026 to October 5, 2026: 720 responses, all by the pinned provider and with no deviation from the route; 719 complete and in valid JSON (Gemini's, in the forced mode, to variant C05-v2 entered a loop up to the token limit and counts as invalid); total cost US$ 35.62. In the manual judgment, the two judges judged 225 cases and agreed on 217 (Cohen's kappa 0.85); 8 cases came to count as detections, all in the open mode. The numbers are in `PROTOCOL.md`.

In `experimento/julgamento/`: `casos.json` and `julgamento.html` (the cases, as the judges saw them), `chave.csv` (the model and the mode of each case), `votos-juiz-1.csv` and `votos-juiz-2.csv`, `divergencias.csv` and `consenso.csv`, and `resultado.csv` (the final vote of each case and who decided it).

## How to reproduce

There are two ways: reapplying the criterion to the published responses, at no cost, or calling the models again.

Requirements: Python 3.12 (the version used) and [uv](https://docs.astral.sh/uv/), which builds a temporary environment with the dependencies of `experimento/requirements.txt`; PHP only to redo the audit of the variants. The commands run from the root of the package.

### Reapplying the criterion (no cost, no key)

```bash
uv run --no-project --with-requirements experimento/requirements.txt python experimento/harness.py preparar
uv run --no-project --with-requirements experimento/requirements.txt python experimento/analisar.py
```

- `preparar` downloads `CaixaController` from PDVLaravel at the pinned commit, checks its SHA-256 and that of the variants, applies the neutralization and assembles the 90 inputs. The generated `entradas.json` must be identical to the published one.
- `analisar.py` applies the detection criterion to the responses in `experimento/resultados/respostas/`, applies the final vote of the manual judgment (`experimento/julgamento/resultado.csv`) and rewrites the CSV files of `experimento/resultados/`, which must come out equal to the published ones. With `--sem-julgamento`, it gives only the result of the criterion.
- `experimento/compilar-resultados.sh tudo` compiles the responses into a readable report (`experimento/resultados/relatorio.md`).

### Calling the models again (at a cost)

1. Create a key on [OpenRouter](https://openrouter.ai/settings/keys) and save it in `experimento/.env` (template in `experimento/.env.example`). The account must allow paid endpoints that train on the prompts, because DeepSeek's official endpoint does.
2. Check the access, at no cost: the key, the models in the public catalog and the 720 calls assembled.
   ```bash
   experimento/conferir-acesso.sh
   ```
3. Run. Each script shows the estimated cost and time and asks for confirmation before calling.
   ```bash
   experimento/teste-linha-de-base.sh     # the baseline: 8 calls
   experimento/rodar-piloto.sh            # the pilot: 88 calls
   experimento/rodar-completa.sh          # everything: 720 calls
   ```
   - The full run cost US$ 35.62 in 720 calls (October 2, 2026 to October 5, 2026). Added up, the calls of each model took from 0.8 h (Claude) to 4.3 h (DeepSeek); the four models run in parallel, one queue each.
   - To run only a set of CS or one model: `--cs C11-C17`, `--modelo DeepSeek`, `--modo aberto` (details in `experimento/README.md`).
   - The published responses are in `experimento/resultados/respostas/` and are not redone: to call again, move the directory first.
4. Analyze and assemble the manual judgment:
   ```bash
   uv run --no-project --with-requirements experimento/requirements.txt python experimento/analisar.py
   uv run --no-project --with-requirements experimento/requirements.txt python experimento/julgamento/montar.py
   ```

The models are not deterministic, and the providers replace the snapshots and remove them from the catalog. A new run may give different responses, even with the same snapshot. That is why the raw responses are published: they allow checking and redoing the analysis without calling the models.

## What is not included, and why

- **PDVLaravel.** The project declares no license. `preparar` downloads from GitHub only `CaixaController`, at commit `98cddb84521765c29ff7ed691d7f5ba325cc7edc`, and checks its SHA-256. The variants contain no PDVLaravel code.
- **The text of the inputs and the assembled prompts.** They contain `CaixaController` and stay in the work area (`experimento/trabalho/`), which `preparar` and `testar` recreate.
- **The OpenRouter key** (`experimento/.env`).

## Generative AI support

The prompts, the execution and analysis scripts, the audit of the variants, which identified what in them could give the CS away to a model, and the synonym list were prepared with the support of a generative AI assistant (Claude Opus 5.5, by Anthropic). The audit and the synonym list were validated by the first author, and the prompts and the scripts were tested before the full run, in a test with the baseline and in a pilot. The manual judgment was done by the first author and by an invited developer. The English documentation of this copy was translated with the support of another assistant by Anthropic (Claude Fable 5.2).

## Licenses

- **Code:** the scripts, the prompts, the configuration of the models, the judgment page and the variants are under the MIT license ([LICENSE](LICENSE)). The variants come from the package of a prior experimental study, under the same license.
- **Data and results:** `dados/`, `experimento/neutralizacao.csv`, `experimento/resultados/`, the data of the judgment, this README and the protocol are under the CC BY 4.0 license ([LICENSE-DADOS](LICENSE-DADOS)).

## How to cite

Omitted for the double-blind review.
