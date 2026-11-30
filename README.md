# wiarc2026-experiment

Reproducibility package and raw experimental artifacts for the WIARC 2026 paper **"A Reproducible Semantic Benchmark for Multivendor DSM-to-CLI Translation"**.

This repository contains the frozen benchmark definition used in the paper, the final paper PDF, the raw outputs generated during the experiment, the final figures, and basic reproducibility metadata.

The experiment evaluates `dsm2cli` through the `dsm2cli-bench` suite under a controlled protocol with fixed judges, repeated executions, and multivendor scenarios. The benchmark covers **3 vendors**, **5 use cases**, **5 translators**, and **10 repetitions per experimental cell**, totaling **750 executions**. Semantic evaluation is performed by a fixed panel of three judges, and the paper explicitly distinguishes semantic failures from infrastructure-related faults such as provider outages and judge-side failures. fileciteturn4file1 fileciteturn4file2

## Repository purpose

This repository is intentionally focused on the **WIARC 2026 experiment only**.

It complements, but does not replace, the two software repositories used in the study:

- `dsm2cli`: service/API that executes DSM-to-CLI translation requests
- `dsm2cli-bench`: benchmark suite that orchestrates scenarios, profiles, rounds, and artifact collection

Recommended repository roles:

- `dsm2cli/`: implementation of the translation service
- `dsm2cli-bench/`: generic benchmark suite and execution tooling
- `wiarc2026-experiment/`: frozen experiment package for this specific paper

## Repository contents

```text
wiarc2026-experiment/
├── README.md
├── LICENSE
├── paper/
│   └── SBRC2026_WIARC.pdf
├── frozen/
│   ├── manifests/
│   │   └── main_wiarc2026.json
│   ├── profiles/
│   │   ├── p01_openai.json
│   │   ├── p02_anthropic.json
│   │   ├── p03_gemini.json
│   │   ├── p04_deepseek.json
│   │   └── p05_xai.json
│   └── scenarios/
│       └── *.json
├── data/
│   └── raw/
│       └── <750 run directories>
├── figures/
│   ├── fig1_quality_vs_reliability.png
│   ├── fig2_heatmap_translator_vendor.png
│   └── fig3_h3_regression.png
├── tables/
├── checksums/
└── reproducibility/
    ├── versions.md
    ├── environment.md
    ├── workflow.md
    └── decisions.md
```

## What is frozen in this repository

The `frozen/` directory stores the exact benchmark inputs used to define the experiment:

- **manifest**: the execution matrix used in the final run
- **profiles**: the five translator profiles evaluated in the paper
- **scenarios**: the 15 multivendor DSM scenarios used in the benchmark

This separation is intentional: `dsm2cli-bench` may continue evolving, while the files in `frozen/` document the exact experiment definition associated with the paper.

## Raw artifacts

The directory `data/raw/` contains the original per-run outputs produced by `dsm2cli-bench`.

Each run directory follows a naming convention similar to:

```text
2026-03-29t23-36-42z_arista_uc2_p04_deepseek_round01_r01/
```

and typically contains:

- `request.json`: full request sent to the translation service
- `response.json`: full service response, including judges and telemetry
- `meta.json`: execution metadata used by the benchmark suite
- `cli.txt`: extracted CLI candidate returned by the translator

These raw artifacts should be treated as the **primary record** of the experiment.

## Reproducibility metadata

The directory `reproducibility/` records the minimum metadata needed to understand and repeat the study:

- `versions.md`: pinned repository commits for `dsm2cli` and `dsm2cli-bench`
- `environment.md`: host environment and required API credentials
- `workflow.md`: reproduction workflow
- `decisions.md`: documented interpretation and curation decisions used in the paper

In the current version, the pinned commits are:

- `dsm2cli-bench`: `a60b2ea347d48bda4ddd6b737e34003dcbe705c9`
- `dsm2cli`: `1d57a5e6320222b4ed99a6c84b05b440b1819d8f`

## Figures included

This repository includes the final figures referenced by the paper:

- `fig1_quality_vs_reliability.png`
- `fig2_heatmap_translator_vendor.png`
- `fig3_h3_regression.png`

These correspond to the paper’s discussion of:

- semantic quality versus operational reliability,
- translator-by-vendor behavior,
- and the relationship between outcome dispersion and vote stability. fileciteturn4file8

## How to reproduce the experiment

### 1. Clone the required repositories

```bash
git clone https://github.com/net2d-community/dsm2cli.git
git clone https://github.com/net2d-community/dsm2cli-bench.git
git clone https://github.com/net2d-community/wiarc2026-experiment.git
```

### 2. Checkout the pinned commits

Use the commit hashes documented in `reproducibility/versions.md`.

### 3. Start the `dsm2cli` service

Follow the setup instructions from the `dsm2cli` repository to make the translation API available.

### 4. Configure API credentials

Create the `.env` expected by `dsm2cli-bench` and populate the provider credentials listed in `reproducibility/environment.md`:

- `OPENAI_API_KEY`
- `ANTHROPIC_API_KEY`
- `GEMINI_API_KEY`
- `DEEPSEEK_API_KEY`
- `XAI_API_KEY`

### 5. Use the frozen experiment definition

Copy or reference the files in:

- `frozen/manifests/`
- `frozen/profiles/`
- `frozen/scenarios/`

inside your local `dsm2cli-bench` checkout.

### 6. Run the benchmark

A representative command is:

```bash
python -m dsm2cli_bench.runner \
  --manifest manifests/main_wiarc2026.json \
  --overwrite-global-summary
```

Adjust paths according to your local checkout.

## Interpreting the paper results

The paper reports results over the full set of 750 executions, but some analyses use subsets of the raw data after excluding infrastructure-related events or categorically mixed judgment cases. In particular:

- the benchmark totals **750 executions**,
- **17 runs** were reclassified from structural translator failures to **judge faults**,
- and some agreement analyses exclude runs with mixed structural-vs-correct judgments. fileciteturn4file2turn4file4

Those decisions are documented in `reproducibility/decisions.md` and should be considered when deriving secondary summaries from `data/raw/`.

## Scope and limitations

This repository prioritizes **artifact preservation** over convenience packaging.

At this stage it includes:

- the final paper,
- the frozen benchmark inputs,
- the full raw outputs,
- the final figures,
- and the main reproducibility metadata.

It does **not** currently include curated summary tables or postprocessed aggregate datasets. Those can be added later without changing the role of this repository as the canonical raw artifact package for the WIARC 2026 experiment.

## Errata

- **OpenAI judge model.** The OpenAI judge of the panel was `gpt-5-mini`, as recorded in the frozen profiles and in all 750 `request.json` files. `reproducibility/versions.md` (now corrected) and the conference paper (Section 3.4) name it `gpt-5.4-mini`, which is incorrect.
- **Huawei platform label.** The `device.platform` field of the five Huawei scenarios reads `VRP 8`, but the device model of the same scenarios (`S5735-L48T4X-A1`) runs VRP V200 (VRP 5.x), not VRP 8 (V800, YunShan). The field was sent to the translator and judge models as part of the device metadata in every run of the WIARC 2026 campaign, so it is kept unchanged here to preserve the scenarios exactly as executed; when reusing the scenarios, read `VRP 8` as the VRP V200 release line of the S5735 series.

## Citation

If you use this repository, please cite the corresponding paper available in:

```text
paper/SBRC2026_WIARC.pdf
```

## License

Unless otherwise noted, the contents of this repository are distributed under the
Creative Commons Attribution 4.0 International (CC BY 4.0) license.

This includes the preprint, frozen benchmark inputs, documentation, figures, and
experimental artifacts made available in this repository.

Model names, trademarks, and third-party service outputs remain subject to their
respective owners and applicable terms.