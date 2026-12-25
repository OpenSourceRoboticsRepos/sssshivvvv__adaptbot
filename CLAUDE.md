# CLAUDE.md

Guidance for working with this repository (AdaptBot, ICRA 2025, arXiv 2502.02067).

## What it is

AdaptBot asks a language model for a task (a recipe, a cleaning job), gets a list of actions, checks and corrects it with a
knowledge graph (`*.ttl`, read with rdflib) and "executes" it by changing the graph. Three frameworks are compared on the
same first answer: `LLM_only`, `LLM_KG` and `LLM_KG_Human` (the human adds missing items to the graph).

## Layout

- `code/GPT3.5`, `code/GPT4`: the same scripts for two models; GPT-3.5 uses Azure OpenAI, GPT-4o the OpenAI service. Both are paid.
- `<model>/{cooking,cleaning}_domain/stitching_everything.py <feedback rounds> <graph>`: runs all tasks of `kitchen.json` / `new_domain.json`.
- `<domain>/<framework>/stitching_everything_exp.py`: loop of one framework. `utils/misc_funcs.py`: parser, correction, questions to the
  human, requests. `utils/actions.py`: the actions of the robot.
- `<domain>/<framework>/initial_onto.ttl`, `updated_onto.ttl`: knowledge graph before and after the actions.

The last commit renamed `functions/` to `utils/`, but the code still opens `functions/actions.py` (issue 1). Fix without
an edit: a link `functions -> utils` in each framework folder.

## Docker

```bash
docker build -t osrr/sssshivvvv__adaptbot:demo .
docker run --rm --network none osrr/sssshivvvv__adaptbot:demo
```

- `docker/fetch_records.sh`: gets the recorded experiments (192 `results.json`) from commit d65fe35; later commits do not have them.
- `docker/adaptbot_demo.py`: `--part recount` (averages of the recordings against Tables I and II), `graph` (size of the graphs), `parser`
  (correction of the recorded raw answers), `replay` (whole pipeline with recorded answers), `live` (real requests with your own key or server, see `docker/README.md`).
  Default: recount and 6 cleaning tasks per model (about 5 minutes); `--full` runs all tasks. Versions of the code: `head` (released), `records` (commit
  d65fe35), `fixed` (`gen_final()` repaired), `patched` (all of `docker/suggested_fixes.sh`), `patched-pan` (the same with the recorded pan).
  The exit code only covers the working parts; `-e STRICT=1` asks for all criteria.
- `docker/replay.py`: runs the unchanged scripts; replaces the OpenAI client by the recordings and the human by the answer "no".
- `docker/records.py`: reads the recordings.
- Results go to `$DEMO_OUT` or a temporary folder. No GPU, no key, no network.
