# Protocol of the experiment

An experiment evaluating language models, planned according to Wohlin et al. (2012) and reported according to the guidelines of Jedlitschka et al. (2008):
- the **treatments** are the models and the question modes;
- the **objects** are the variants of each CS;
- the **dependent variable** is the detection of each variant.

## Goal and research questions

In the GQM format: *analyze* four language models *for the purpose of* evaluating their ability to detect CS and the cost of this detection *with respect to* the CS reported in studies on PHP web applications, *from the point of view of* developers and researchers, *in the context of* an open-source Laravel web application.

- **RQ1:** Which CS does each model detect, with and without the CS catalog in the prompt?
- **RQ2:** How much do the models agree with each other?
- **RQ3:** How much does detection cost, in tokens, time, and money?

## Code Smells

The 38 CS are the catalog of a systematic literature review, which gathered the CS reported in the studies on PHP web applications (`dados/cs-experimento.csv`).

## Variants and project

The 89 variants and the way of injecting them come from a prior experimental study, with static analysis tools, and are published in its package (release v1.0; address omitted for the review). Here they are used unchanged, copied into `experimento/exemplos/` and checked file by file against `experimento/exemplos.sha256`. The conventions are in `experimento/exemplos/README.md`: two variants for 25 CS and three for 13, written from the definition of each CS.

Project: PDVLaravel (https://github.com/Lucasczm/PDVLaravel), commit `98cddb84521765c29ff7ed691d7f5ba325cc7edc`. Each variant is applied to the original version, one at a time:
- **Members** (52 variants): the body of the class `Fragmento` in the variant's `membros.php` is inserted at the end of the class `app/Http/Controllers/Admin/CaixaController.php` (232 lines), before its closing brace, after a blank line. The original lines, except the final brace, keep their numbers.
- **Files** (36 variants): new classes and views, for the class CS and those of HTML, CSS and JavaScript.
- **Members and files** (1 variant): the two types combined.

The support file `Referencias.php` of the source study, which only references the new classes for one of the tools, is not used.

## Inputs

Each input has only the files the variant touches: `CaixaController` with the inserted members, the new files, or both. Each file comes with its path and numbered lines, so that the model can point to where each CS is. The baseline is `CaixaController` without injection. There are 90 inputs (`experimento/resultados/entradas.json`).

### Neutralization

In the source study, the variants did not need to hide the CS from whoever reads the code; a model reads names and comments. Before the experiment, an audit read what the model would see in each variant (`experimento/auditoria/`) and recorded what could give away the CS or the experiment itself (`experimento/neutralizacao.csv`, validated by the first author):
- the namespace and the paths with the identifier of the CS (`App\Experimento\C11\V1`, `resources/views/experimento/...`), replaced with `App\Pdv` and with the project's view directories;
- the comments that describe the CS, in five variants;
- two method and class names.

The replacement is made when the inputs are assembled, by exact text substitution, without editing the variants and without changing the numbers of the inserted lines. Each rule has to apply the expected number of times; afterwards, no input may contain "experimento", "fragmento", "variante" or a CS identifier. The neutralization reaches 39 of the 90 inputs.

## Models and access

| Model | Id on OpenRouter | Snapshot | Pinned provider | Response | Temperature |
|---|---|---|---|---|---|
| ChatGPT | `openai/gpt-5.6-sol` | `openai/gpt-5.6-sol-20260709` | OpenAI | JSON schema | does not accept the parameter |
| Claude | `anthropic/claude-opus-5.5` | `anthropic/claude-opus-5.5-20260921` | Anthropic | JSON schema | does not accept the parameter |
| Gemini | `google/gemini-3.1-pro-preview` | `google/gemini-3.1-pro-preview-20260219` | Google AI Studio | JSON schema | default (1), recommended by the maker |
| DeepSeek | `deepseek/deepseek-v4-pro-0813` | `deepseek/deepseek-v4-pro-20260813` | DeepSeek | valid JSON, no schema | 0 |

- **Intermediary:** all the calls go to OpenRouter (https://openrouter.ai), with a single key. Each call pins the endpoint of the origin provider (`provider: {order: [<provider>], allow_fallbacks: false, require_parameters: true}`): the request does not go to another provider, and it fails if the provider does not accept some parameter, instead of going on without it.
- **Features turned off:** the plugins the account may turn on by default (JSON repair, prompt compression, web search) and OpenRouter's response cache. For the OpenAI and Anthropic models, OpenRouter submits the input to a content moderation, which does not alter it.
- **Record:** each response stores the snapshot and the provider that served it, the routing metadata, the tokens, the time and the cost charged. A response served off the route is saved with the deviations (`desvios`).
- **Data policy:** only providers that do not train on the prompts (`data_collection: "deny"`), except DeepSeek, whose official endpoint trains on them (`"allow"`). The code sent is public.
- **Parameters:** the defaults of each model, including reasoning. The output limit is 64,000 tokens, close to the maximum of the most restrictive provider, so that no response is cut.

## Prompts

The prompts are in `experimento/prompts.py`, in Portuguese and the same for all models, including the format instruction. The system prompt is neutral. There are two modes:
- **Open:** the model receives only the code and the request for a complete check, and lists the CS it finds, with name, file, line range and justification.
- **Forced:** the model also receives the catalog of the 38 CS, with the descriptions of the systematic review, and says, for each item, whether it is present and where. The items are numbered in a random order (seed `20261001`), the same for all models and inputs, so that the number does not suggest the CS.

The response is JSON. The schema is validated by the provider where it accepts one; for DeepSeek, only the validity of the JSON is guaranteed.

## Procedure

1. **Preparation:** download of `CaixaController` at the pinned commit, check of the sources by SHA-256, neutralization and assembly of the 90 inputs (`harness.py preparar`).
2. **Test:** the baseline in the four models and two modes (8 calls), to check the route, the format and the cost.
3. **Pilot:** the baseline, the first variant of each of the nine categories of the catalog and the only members-and-files variant (11 inputs, 88 calls), to check the detection criterion and the synonym list. The 88 responses became part of the full run; after the pilot, only the synonym list changed (see below).
4. **Full run:** the 90 inputs in the four models and two modes, 720 calls, one per input, model and mode. The calls of each model follow one after the other, and the four models run in parallel; the calls are independent, with no conversation and no cache.
5. **Analysis:** the detection criterion is applied to the recorded responses (`analisar.py`).
6. **Manual judgment:** the cases the criterion does not decide and a sample of the automatic decisions (`julgamento/`); the final vote enters the analysis (`analisar.py` again).

- **Invalid responses:** a response with invalid JSON counts as the model's response, with the CS not detected, and is not redone, including the one that repeats the same fragment up to the token limit.
- **Retries:** only what the provider refused before generating anything, and which is not charged, is tried again, up to 6 times (rate limit, full credit reservation, server error), including when OpenRouter returns the server error inside a response with no response from the model. A timeout, a dropped connection or a response with no response from the model and no retryable error become an error, and the call is redone in a later round. The timeout of each call is 20 minutes.

The full run went from October 2, 2026 to October 5, 2026 (the test and the pilot, on October 2, became part of it; the rest ran on October 3 and October 5, by CS category). The 720 responses were served by the pinned provider, on the first attempt, with no deviation from the route; 719 came complete and in valid JSON. The only invalid one is Gemini's, in the forced mode, to variant C05-v2, which repeated the same fragment up to the limit of 64,000 tokens; by the protocol, it counts as the model's response, with the CS not detected. Total cost: US$ 35.62.

## Detection criterion

A model detects a variant, in a mode, when the response has a finding that satisfies three conditions:

1. **It names the CS of the variant.** In the open mode, with a name that matches a *specific* synonym of the CS in `dados/sinonimos.csv`; in the forced mode, by marking the item of the CS as present.
2. **It points to what the variant injected:** a new file or a line range that crosses the lines inserted into `CaixaController`.
3. **It is not the finding the baseline already had:** the same CS, in the same line range, with up to three lines of slack at each end, after correcting the shift of the lines that come after the injection.

A finding that satisfies conditions 2 and 3 with a *broad* synonym of the CS (such as *Large Class* or "dead code", which may cover several CS) counts neither as a detection nor as an error: it goes to the manual judgment. The other findings of each response enter only as a count, without a judgment of each one, and therefore precision is not measured.

A CS is detected by a model, in a mode, when at least one of its variants is detected.

## Synonym list

`dados/sinonimos.csv` has 490 names: 331 specific, which name a single CS, and 159 broad. Each one has its origin:
- `catalogo`: the name in the catalog;
- `rsl`: the names used in the studies of the systematic review;
- `regra:Psalm`: rule names of Psalm, a static analysis tool for PHP;
- `proposta`: usual forms in the literature and in Portuguese;
- `piloto`: 15 correct names that the models used for the injected code, in the pilot and in the variants of the first ten CS (C01–C10), and that the list did not have.

The list was validated by the first author and closed with these additions, before the rest of the full run (C11–C38); what the responses brought anew after that did not enter.

The matching is done by script (`experimento/sinonimos.py`), with the name and the synonym normalized in the same way: camelCase split, no accents or punctuation, plural and gender unified. Since the splitting of camelCase depends on capitalization ("JavaScript" becomes two words, "javascript" stays one), the two forms are also compared without splitting camelCase, and the name matches if any of the comparisons matches. This comparison was added during the full run, when it was seen that lowercase synonyms with "javascript" did not match responses that wrote "JavaScript"; the list did not change, and the effect, on the 361 combinations recorded until then, was of 5 non-detections that became detections, all in the open mode. A name matches a synonym when it contains its words in the same order, with at most one word between two of them. Between two specific synonyms in which one contains the other, the longer one holds. Each CS has at least three specific synonyms, and no specific synonym matches another CS.

## Manual judgment

Two judges judge, each on their own: the first author and an invited developer, with 5 years of experience with PHP and with web applications, who already knew CS and took no part in the design of the study. In the data, they appear only as judge 1 and judge 2. The cases are:
- **all the cases "to be judged":** only a broad name links the finding to the CS of the variant;
- **all the non-detections with a finding in the injected code** that uses no name of the CS, specific or broad, because the CS may have been described with words the synonym list does not have. The findings that name the CS and fall by condition 3 are not shown, because the criterion decides them. The non-detections with no finding in the injected code do not enter;
- **a random sample** (seed `20261003`) of 20 automatic detections.

In the cases "to be judged" and in the non-detections, a final "yes" vote counts as a detection. In the non-detections and in the detections of the sample, the vote also measures how much the automatic matching agrees with the human judgment. The initial design judged only 20 sampled non-detections, for this measure; it was extended before the judgment, during the full run.

The judge does not see which model answered: the cases have neutral ids (J01, J02...) in random order, and the model and the mode stay only in the key. The judgment page shows the definition of the CS, the form of the variant, the injected code and the findings of the response in that code, with the model's justification, and asks whether any of them points to the CS described (yes, no or unsure). Before the cases, it gives the guidelines on how to decide and three commented examples, for calibration: a detection in the open mode, one in the forced mode and a non-detection, which the criterion decides and which stay out of the sample. The agreement between the judges is measured by Cohen's kappa. The disagreements and the unsure votes are decided by consensus between the two and, where there is no agreement, by the second author.

In all, 225 cases were judged: 54 to be judged, 151 non-detections with a finding in the injected code and 20 detections of the sample. The judges agreed on 217 (Cohen's kappa 0.85), with no unsure vote; the 8 disagreements were resolved by consensus, none by the second author. A total of 8 cases came to count as detections (4 to be judged and 4 non-detections), all in the open mode: 3 of ChatGPT, 3 of Claude and 2 of Gemini; the other 50 cases to be judged stayed as non-detections. The 20 detections of the sample were confirmed. In the 171 cases the criterion decides (the non-detections and the sample), the automatic matching agrees with the judgment in 167 (kappa 0.90).

## Analysis

The analysis is descriptive, with no statistical tests. For each CS, model and mode, the result is "all", "some" or "no" variant detected. From there:
- **RQ1:** the CS detected by each model, in each mode;
- **RQ2:** the agreement between the models, variant by variant, and the cumulative coverage, with the models added in the order that adds the most CS;
- **RQ3:** the input, output and reasoning tokens, the time and the cost by model and mode, from the recorded responses.
