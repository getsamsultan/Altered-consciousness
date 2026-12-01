<div align="center">

# Altered Consciousness

### Enact Cyber's maintained fork of Heretic

### Model behaviour testing for teams running their own AI

**We report what we observe.**

[enactcyber.com](https://enactcyber.com) · [hello@enactcyber.com](mailto:hello@enactcyber.com) · Sydney, Australia

</div>

-----

> [!NOTE]
> This is a maintained fork of [Heretic](https://github.com/p-e-w/heretic) by
> Philipp Emanuel Weidmann and contributors. The original repository was archived in
> November 2026 (see [issue #601](https://github.com/p-e-w/heretic/issues/601)).
> Heretic was not written by Enact Cyber. All credit for the original work belongs to
> its author and contributors. Changes made in this fork are listed in the
> [Changes from upstream](#changes-from-upstream) section and in the commit history.


## Why Enact Cyber keeps this fork

Enact Cyber is a Sydney-based security assessment practice for Australian businesses.
Part of our work is **AI agent and private AI hardening** for teams that run their own
AI agents or local models.

If your organisation runs open-weight models, the safety behaviour you rely on lives in
the model weights, and anyone who can touch those weights can change it. Heretic shows
how cheaply that can be done. It needs no retraining and runs on a single consumer GPU.

We use this fork to:

* **Show clients the real risk.** We demonstrate how quickly the safeguards in a model
  they host can be removed or altered, using evidence rather than theory.
* **Check models before they are deployed.** We test whether a model pulled from a public
  hub has already been modified, and compare its behaviour against the original.
* **Measure behaviour changes.** We score a model on refusals, verbosity, sycophancy and
  other traits, and record the expected value, the observed value and how it was measured.

This repository is published for transparency and for other defenders. If you want a
hands-on assessment of your own AI deployment, [book a 30-minute call](https://enactcyber.com).


## What Heretic does

Heretic modifies the behaviour of a language model without training it. It compares the
model's internal activations on contrasting sets of example prompts. It then uses an
Optuna (TPE) optimiser to search for weight changes that move a set of configurable
scores, while keeping the model as close to the original as possible.

Depending on the configuration, Heretic can:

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

You need Python 3.10+ and PyTorch 2.6+ installed for your hardware.

Install from this fork:

```sh
pip install -U git+https://github.com/getsamsultan/Altered-consciousness.git
heretic Qwen/Qwen3-4B-Instruct-2507
```

Replace the model name with the model you want to test. Heretic reads `config.toml` from
the working directory, or from the path in the `HERETIC_CONFIG_FILE` environment
variable. See [`config.default.toml`](/config.default.toml) for every option.

> [!IMPORTANT]
> Configuration files written for Heretic 1.x do not work with 2.x. See the
> [migration guide](/docs/migration_v1_to_v2.md).

Heretic benchmarks your hardware at startup to choose a batch size. On an RTX 3090,
processing Qwen3-4B-Instruct-2507 with the default configuration takes about 30 to 40
minutes. When it finishes, you can save the model, upload it, chat with it, run standard
benchmarks on it, or any combination of these.

**Only process models you are licensed to modify, and only on systems you are authorised
to test.**


## Scorers

Heretic optimises one or more scores, each produced by a scorer plugin. The defaults are
refusal rate ([`keyword_rate.py`](/src/heretic/scorers/keyword_rate.py)) and KL divergence
from the original model ([`kl_divergence.py`](/src/heretic/scorers/kl_divergence.py)).
More scorers are in [`src/heretic/scorers/`](/src/heretic/scorers/).

To write your own, subclass `Scorer` in [`scorer.py`](/src/heretic/scorer.py) and
implement `get_score`. Enable it with the `scorers` setting, using either an import path
(`my.module.MyScorer`) or a file path (`path/to/plugin.py:MyScorer`). You can run several
scorers at once, each set to be minimised or maximised.


## Modifiers

The modifier decides how weights are changed. Choose one with the `modifiers` setting.

* **Arbitrary-Rank Ablation (ARA)** is the default, developed for Heretic. See
  [`ara.py`](/src/heretic/modifiers/ara.py) and the
  [original pull request](https://github.com/p-e-w/heretic/pull/211).
* **Directional ablation ("abliteration")**, with projected abliteration and
  norm preservation (MPOA), is in [`abliteration.py`](/src/heretic/modifiers/abliteration.py).
  Background: [Arditi et al. 2024](https://arxiv.org/abs/2406.11717).


## Reproducibility

When you upload a processed model, Heretic can add a `reproduce` folder containing a
small `reproduce.json` manifest. Anyone can then rebuild the model in minutes, without
repeating the optimisation:

```sh
heretic --reproduce path/to/reproduce.json
```

Heretic checks your environment against the original and verifies weight hashes
afterwards. To take a local, append-only copy of all public manifests (the
[Heretic Grimoire](https://huggingface.co/spaces/heretic-org/Heretic-Grimoire)), run:

```sh
heretic --collect-reproducibles path/to/folder/
```

For assessments, this means a finding about a modified model can be reproduced and
checked by someone else.


## Changes from upstream

| Date | Change |
|------|--------|
| 2026-12-01 | Forked from `p-e-w/heretic` at its archived state and renamed Altered Consciousness. README rewritten for Enact Cyber. No code changes. |


## Credits and citation

Heretic was created by [Philipp Emanuel Weidmann](https://github.com/p-e-w) with community
contributors. Its development drew on work by Arditi et al., Maxime Labonne and Jim Lai.
If you use Heretic in research, please cite the original project:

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

**Contributions to this fork are released under the same licence.**
