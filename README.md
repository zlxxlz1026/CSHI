# CSHI · User simulation for conversational recommendation

**English** · [简体中文](README.zh-CN.md) &nbsp; | &nbsp; [ACM](https://doi.org/10.1145/3696410.3714858) · [PDF](https://dl.acm.org/doi/pdf/10.1145/3696410.3714858) · [arXiv](https://arxiv.org/abs/2405.08035) · [BibTeX](#citation)

[**A LLM-based Controllable, Scalable, Human-Involved User Simulator Framework for Conversational Recommender Systems**](https://doi.org/10.1145/3696410.3714858)<br>
Lixi Zhu, Xiaowen Huang, Jitao Sang · **WWW 2025**

How do you test a movie recommender when the simulated user already knows the answer? If the user names the target movie in the first turn, the recommender can succeed by repeating it.

**CSHI** (Controllable, Scalable, Human-Involved) uses an LLM to play the user in a conversation with a recommender. Plugins control which preferences the user can express, how they respond to suggestions, and what they learn about their own tastes as the conversation unfolds.

In the demo below, the target is *Saving Private Ryan*. The user's opening reply gives the recommender just one clue — a runtime of two to three hours.

![The sidebar shows Saving Private Ryan and the user's preferences. The chat reveals only a runtime preference.](assets/2.png)

<details>
<summary>More screenshots · Session setup, plugin output and the single-prompt baseline</summary>

**Session setup** — Select a user, target movie and conversation mode in the [Streamlit app](src/app.py).

![CSHI session setup with movie attributes in the sidebar](assets/1.png)

**Plugin output** — Inspect the movie attributes that `plugin3` used to initialize the session.

![Plugin inspector showing the target movie metadata](assets/3.png)

**Single-prompt baseline** — Compare the same task with a [prompt-based simulator](src/pages/Simple_User_Sim.py).

![Single-prompt simulator with a prompt editor and the opening exchange](assets/4.png)

</details>

## Explore a session offline

The repository includes a [snapshot for *Toy Story*](src/output/1/Toy%20Story%281995%29.json) taken before the first turn. From the repository root, inspect it with Python 3. This needs no API key or third-party packages.

```bash
python3 - <<'PY'
import json
from pathlib import Path

state = json.loads(Path("src/output/1/Toy Story(1995).json").read_text(encoding="utf-8"))
print(state["real_time_preference_list"][0])
print("Known", state["known_tag_dict"])
print("Latent", state["unknown_tag_dict"])
PY
```

The user can describe the genre, cast and runtime. The director (*John Lasseter*) and decade (*90s*) are still latent.

Suppose the recommender suggests a different film and mentions “John Lasseter”. The user can reject that film and still realize they want a movie by that director. [Plugin 8](src/plugins/plugin8/plugin8.py) looks for literal matches in a rejected suggestion, moves matching values into the known preferences and updates the reply. This illustrates the next step in the code. The snapshot itself contains no dialogue.

## How a turn works

The [plugin manager](src/plugins/plugin_manager.py) runs handlers in ascending priority order. Each handler reads and updates a shared [message](src/plugins/message.py).

| Stage | What happens | Implementation |
| --- | --- | --- |
| `user_profile_init` | Load the user's history for personalized answers. | [Profile](src/plugins/plugin2/plugin2.py) |
| `real_time_preference_init` | Derive preferences from the target movie, exclude its title and separate known from latent attributes. | [Preferences](src/plugins/plugin3/plugin3.py) |
| `handle_message` | Identify a question, recommendation or casual remark. | [Intent](src/plugins/plugin6/plugin6.py) |
| ↳ Question | Look for relevant movies in the user's history, then fall back to current preferences. | [History](src/plugins/plugin5/plugin5.py) · [Fallback](src/plugins/plugin4/plugin4.py) |
| ↳ Recommendation | Check for the target title and generate feedback. A rejection can reveal a latent preference. | [Decision](src/plugins/plugin7/plugin7.py) · [Update](src/plugins/plugin8/plugin8.py) |
| ↳ Chit-chat | Bring a known preference into the conversation. | [Chit-chat](src/plugins/plugin9/plugin9.py) |

[Stage configuration](src/plugins/stages_config.json) sets the execution order. [Plugin settings](src/plugins/plugins_config.json) control model names, attributes and triggers. You can add a handler for a new behavior without rewriting the other plugins. The paper also describes how a person can edit a profile or join the dialogue to steer the conversation.

> **Preference settings** — The current `plugin3` takes the first `k1` non-title attributes as known and treats the rest as latent. It reads `k2` but does not use it to limit the split. With the checked-in `k1 = 100`, all configured non-title attributes fit in the known set. The saved example illustrates a different split.

## Evaluation

The study evaluates recommenders in two settings. **ReDial** and the movie subset of **OpenDialKG** supply annotated dialogue histories. **MovieLens** supplies interaction histories, and each conversation starts from scratch.

On MovieLens, how much does the measured success rate change when successes involving target leakage are excluded?

| User simulator | SR@10 | SR@10 excluding leakage | Drop |
| --- | ---: | ---: | ---: |
| iEvaLM | 74.2% | 68.8% | 5.4 pp |
| CSHI | 90.6% | 90.2% | 0.4 pp |

[Preprint, §3.2, Table 2](https://arxiv.org/pdf/2405.08035#page=6). SR@10 measures the recommender's success within ten turns. The drop is in percentage points. These figures describe recommender performance under each simulator. They do not measure how closely simulated replies resemble human ones.

## Working with the research code

The offline snapshot is ready to inspect. Running the original interactive demo requires some setup and code changes in a fresh checkout.

- **Entry points** — [Streamlit](src/app.py) and the [command-line example](src/main.py) use [UserSimAgent](src/user_sim_agent.py). The separate [UserSimV3](user_sim_agent.py) calls both initialization stages in `reset()`.
- **Paths and profiles** — The loader still references `../Agent4CRS/plugins/` and `Agent4CRS.plugins`. Align these paths and imports with `src/plugins/`. The app expects `./user_profile/<id>.json` with `test_items`. Plugin 5 looks in a dataset-specific subdirectory. The [MovieLens archive](src/data/moivelens-1m.zip) contains raw data. Generated profiles and the `exp1_user_profile.jsonl` input for plugin 2 are absent.
- **Models and dependencies** — The demo imports Streamlit, AutoGen, pandas, Tenacity and the legacy OpenAI API (`openai.ChatCompletion.create`). Versions are unpinned. [Configuration](src/config.py) overwrites the API key with a placeholder. Read credentials from the environment instead, and align AutoGen's `OAI_CONFIG_LIST`, model filters and plugin model names with your provider. Keep credentials out of Git.

## Citation

If you use CSHI in your research, please cite the [WWW 2025 paper](https://doi.org/10.1145/3696410.3714858).

```bibtex
@inproceedings{zhu2025cshi,
  author    = {Zhu, Lixi and Huang, Xiaowen and Sang, Jitao},
  title     = {A {LLM}-based Controllable, Scalable, Human-Involved User Simulator Framework for Conversational Recommender Systems},
  booktitle = {Proceedings of the ACM on Web Conference 2025},
  series    = {WWW '25},
  year      = {2025},
  pages     = {4653--4661},
  publisher = {Association for Computing Machinery},
  doi       = {10.1145/3696410.3714858},
  url       = {https://doi.org/10.1145/3696410.3714858}
}
```
