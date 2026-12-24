# Reviewer Selection-Target Validity

Analysis code and aggregate results for **The Selection-Target Problem in AI-Assisted Science: Reviewer Novelty and Later Scientific Uptake**.

Research draft: **1 October 2026** · Code and aggregate results: **2 October 2026**

**Do higher reviewer novelty scores identify papers that later attract more citations?** Among 3,443 matched papers, empirical novelty scores had a stronger association with later citation uptake than technical novelty scores.

| Reviewer score | Rank correlation adjusted for year and acceptance |
|---|---:|
| Empirical Novelty and Significance (ENS) | 0.188 |
| Technical Novelty and Significance (TNS) | 0.009 |

The [results](RESULTS.md) also compare selection at a fixed reading budget and sensitivity to missing outcomes. Citation uptake measures attention, not intrinsic scientific value or the causal effect of deploying a selector.

## Version and scope

This release corresponds to the corrected 19-page research draft. The joint comparison uses 3,443 papers matched by title and author with TNS, ENS and Recommendation scores. The missing-outcome analysis uses a broader pool of 4,867 papers. The earlier AI for Meta-Science workshop version used 3,839 papers and reported adjusted TNS and ENS correlations of 0.017 and 0.192. The estimates above supersede those results.

The [checksum manifest](MANIFEST_SHA256.json) identifies the code and results in this repository. The manuscript is not bundled here.

## Quick start

Python 3.11 or newer:

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python scripts/verify_release.py
python -m unittest discover -s tests -v
```

Expected output: the verifier reports `status: PASS` for 15 manifested files and the unit suite reports six passing tests. Tests cover rank residualization, fractional allocation of tied scores, and missing-outcome endpoints against independent enumeration. After dependency installation, these small CPU-only checks run offline in seconds without empirical data, API keys or model calls. A GPU is unnecessary.

## Replay the empirical results with eligible local inputs

Supply `verified_link_rows.csv` and `score_observed_population.json` in a directory outside this checkout, using the schema in [INPUTS.md](INPUTS.md):

```sh
python scripts/replay_results.py --data-dir ../eligible-selection-inputs
```

Expected output is JSON with `status: PASS`, `current_joint_rows: 3443`, `selection_panels: 6`, and `bound_endpoints: 24`. The script compares cumulative and fixed-horizon raw/adjusted point estimates, six 10%-budget panels and all 24 bound endpoints against saved results. It does not write to the release.

This command was tested locally against retained eligible inputs and completed in about two seconds on a CPU, without API calls; runtime depends on hardware. A public checkout alone cannot reproduce the empirical values because the input rows are not distributed. The replay does not reconstruct matching, citation histories, bootstrap intervals, secondary model fits or historical provider state. Fresh API queries cannot be assumed to recover the original snapshots exactly.

## Paper results and commands

| Matching research-draft result | Available evidence and replay |
|---|---|
| Figure 1 / Table 2: matched reviewer-score associations | `scripts/replay_results.py --data-dir ...` recomputes point estimates from eligible inputs; intervals are saved in `results/corrected_results.json`. |
| Table 3 / Tables 8–9: 10%-budget selection | The same command recomputes six panels; saved bootstrap intervals are not regenerated. |
| Table 4: missing-outcome bounds | The same command recomputes 24 bound endpoints in `results/missing_outcome_bounds.json`. |
| Tables 10–12: direct pool contrasts and budget sensitivity | Frozen outputs in `results/decision_pool_comparisons.json`; not recomputed by this package. |
| Reviewer-composition and secondary profile analyses | Frozen aggregate files in `results/`, including adverse scorer-portability results; detailed coverage in [RESULTS.md](RESULTS.md). |

`MANIFEST_SHA256.json` covers the complete release file inventory. Integrity checks and synthetic tests are not empirical replication.

## Data and rights

This compact release contains code and aggregate results, not the underlying dataset. Row-level API-derived outcomes, source texts, individual human ratings and provider logs are excluded pending redistribution/consent clearance. [INPUTS.md](INPUTS.md) specifies required inputs and unreproduced construction steps; [DATA_PROVENANCE.md](DATA_PROVENANCE.md) explains source attribution and restrictions. Project code/documentation retain the [MIT licence](LICENSE); this does not relicense OpenReview or Semantic Scholar data or the externally hosted manuscript.

## Citation

For scientific claims, cite *The Selection-Target Problem in AI-Assisted Science: Reviewer Novelty and Later Scientific Uptake* (research draft, 1 October 2026). For code and aggregate results, cite this repository, the 2 October 2026 release and the commit used.
