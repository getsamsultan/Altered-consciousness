<div align="center">

# Enact Consciousness

### Model behaviour testing for teams running their own AI

**We report what we observe.**

[enactcyber.com](https://enactcyber.com) · [hello@enactcyber.com](mailto:hello@enactcyber.com) · Sydney, Australia

</div>

-----

> [!NOTE]
> Enact Consciousness is maintained by Enact Cyber and is based on original work by
> **Philipp Emanuel Weidmann** and contributors. Enact Cyber did not write the original
> tool, and all credit for it belongs to its author. See [Credits and citation](#credits-and-citation).
> Changes made by Enact Cyber are listed under [Changes from the original](#changes-from-the-original).


## Why Enact Cyber maintains this tool

Enact Cyber is a Sydney-based security assessment practice for Australian businesses.
Part of our work is **AI agent and private AI hardening** for teams that run their own
AI agents or local models.

If your organisation runs open-weight models, the safety behaviour you rely on lives in
the model weights, and anyone who can touch those weights can change it. This tool shows
how cheaply that can be done. It needs no retraining and runs on a single consumer GPU.

We use it to:

* **Show clients the real risk.** We demonstrate how quickly the safeguards in a model
  they host can be removed or altered, using evidence rather than theory.
* **Check models before they are deployed.** We test whether a model pulled from a public
  hub has already been modified, and compare its behaviour against the original.
* **Measure behaviour changes.** We score a model on refusals, verbosity, sycophancy and
  other traits, and record the expected value, the observed value and how it was measured.

This repository is published for transparency and for other defenders. If you want a
hands-on assessment of your own AI deployment, [book a 30-minute call](https://enactcyber.com).


## What it does

Enact Consciousness modifies the behaviour of a language model without training it.
It compares the model's internal activations on contrasting sets of example prompts.
It then uses an Optuna (TPE) optimiser to search for weight changes that move a set of
configurable scores, while keeping the model as close to the original as possible.

Depending on the configuration, it can:

* Suppress refusals (the [default configuration](/config.default.toml))
* Reduce slop ([`config.noslop.toml`](/config.noslop.toml))
* Reduce humour ([`config.nohumor.toml`](/config.nohumor.toml))
* Reduce sycophancy ([`config.nosyco.toml`](/config.nosyco.toml))
* Alter emotional alignment ([`config.emotions.toml`](/config.emotions.toml))
* Shorten responses ([`config.terse.toml`](/config.terse.toml))

It supports most dense models, many multimodal models, several MoE architectures and
many hybrid models. With 4-bit quantisation (`quantization = "bnb_4bit"`), the VRAM it
needs is roughly what you would need to run a quantised copy of the model.


## Usage

You need Python 3.10+ and PyTorch 2.6+ installed for your hardware. Then run:

```sh
pip install -U enact-consciousness
enact-consciousness Qwen/Qwen3-4B-Instruct-2507
```

Replace the model name with the model you want to test. The tool reads `config.toml`
from the working directory, or from the path in the `ENACT_CONSCIOUSNESS_CONFIG_FILE`
environment variable. Any setting can also be passed as an environment variable with the
`ENACT_CONSCIOUSNESS_` prefix. See [`config.default.toml`](/config.default.toml) for
every option.

> [!IMPORTANT]
> Configuration files written for 1.x releases do not work with 2.x. See the
> [migration guide](/docs/migration_v1_to_v2.md). Plugin paths in older configuration
> files must also be updated to the new package name (`enact_consciousness.…`).

The tool benchmarks your hardware at startup to choose a batch size. On an RTX 3090,
processing Qwen3-4B-Instruct-2507 with the default configuration takes about 30 to 40
minutes. When it finishes, you can save the model, upload it, chat with it, run standard
benchmarks on it, or any combination of these.

**Only process models you are licensed to modify, and only on systems you are authorised
to test.**

**Enact Cyber does not publish modified models.** We publish measurements, methods and
reproduce manifests, never a model with its safeguards removed. Uploads are tagged
`enact-consciousness` on Hugging Face; that tag means the model was processed with this
tool, not that Enact Cyber made, checked or endorses it.


## Scorers

The tool optimises one or more scores, each produced by a scorer plugin. The defaults are
refusal rate ([`keyword_rate.py`](/src/enact_consciousness/scorers/keyword_rate.py)) and
KL divergence from the original model
([`kl_divergence.py`](/src/enact_consciousness/scorers/kl_divergence.py)). More scorers
are in [`src/enact_consciousness/scorers/`](/src/enact_consciousness/scorers/).

To write your own, subclass `Scorer` in [`scorer.py`](/src/enact_consciousness/scorer.py)
and implement `get_score`. Enable it with the `scorers` setting, using either an import
path (`my.module.MyScorer`) or a file path (`path/to/plugin.py:MyScorer`). You can run
several scorers at once, each set to be minimised or maximised.


## Modifiers

The modifier decides how weights are changed. Choose one with the `modifiers` setting.

* **Arbitrary-Rank Ablation (ARA)** is the default, developed by the original author.
  See [`ara.py`](/src/enact_consciousness/modifiers/ara.py).
* **Directional ablation ("abliteration")**, with projected abliteration and
  norm preservation (MPOA), is in
  [`abliteration.py`](/src/enact_consciousness/modifiers/abliteration.py).
  Background: [Arditi et al. 2024](https://arxiv.org/abs/2406.11717).


## Reproducibility

When you upload a processed model, the tool can add a `reproduce` folder containing a
small `reproduce.json` manifest. Anyone with the same environment can then rebuild the
model in minutes, without repeating the optimisation:

```sh
enact-consciousness --reproduce path/to/reproduce.json
```

The tool checks your environment against the original and verifies weight hashes
afterwards. To take a local, append-only copy of the public library of reproducible
models on Hugging Face, run:

```sh
enact-consciousness --collect-reproducibles path/to/folder/
```

For assessments, this means a finding about a modified model can be reproduced and
checked by someone else.


## Changes from the original

| Date | Change |
|------|--------|
| 2026-12-01 | Forked from the original repository at its archived state. Renamed to Enact Consciousness: package `enact_consciousness`, command `enact-consciousness`, environment prefix `ENACT_CONSCIOUSNESS_`, Hugging Face upload tag `enact-consciousness`. README rewritten for Enact Cyber. No changes to how models are processed. |
| 2026-12-01 | Version 3.0.0. The project was briefly named Altered Consciousness earlier the same day and was never released under that name. The major version changed because the environment variable prefix changed, so existing setups must update their settings. |


## Credits and citation

This tool is based on **Heretic**, created by
[Philipp Emanuel Weidmann](https://github.com/p-e-w) with community contributors
([original repository](https://github.com/p-e-w/heretic)). The original work drew on
research by Arditi et al., Maxime Labonne and Jim Lai.

If you use this tool in research, please cite the original work:

```bibtex
@misc{heretic,
  author = {Weidmann, Philipp Emanuel},
  title = {Heretic: Training-free language model modification},
  year = {2025},
  publisher = {GitHub},
  journal = {GitHub repository},
  howpublished = {\url{https://github.com/p-e-w/heretic}}
}
```


## Licence

Copyright © 2025-2026 Philipp Emanuel Weidmann (<pew@worldwidemann.com>) + contributors.
Modifications © 2026 Enact Cyber (ABN 89 018 036 700).

This program is free software: you can redistribute it and/or modify it under the terms
of the GNU Affero General Public License as published by the Free Software Foundation,
either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY;
without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
See the GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License along with this
program. If not, see <https://www.gnu.org/licenses/>.

**Contributions to this project are released under the same licence.**
