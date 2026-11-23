The current SynGPipe notebook offers six choices. All synthesizers are trained using the **Train (Real)** dataset. The generated synthetic dataset has the same number of rows as the training set.

## Synthesizer options

| Type | Name in SynGPipe | Implementation / description |
|------|------------------|------------------------------|
| Baseline | **Baseline: Identity** | Copies the training data for the modelled columns. The notebook excludes datetime/ID-style columns from modelling. |
| Statistical | **GaussianCopula** | Local implementation in `synthesizers/gauss_copula/copula.py`. |
| GAN-based | **WGP: CTGAN** | Local CTGAN implementation in `synthesizers/ctgan/wgpctgan.py`, trained with Wasserstein loss and gradient penalty (WGAN-GP). |
| DP-based | **DP: AIM** | SmartNoise Synth method `aim`. |
| DP-based | **DP: MWEM** | SmartNoise Synth method `mwem`. |
| DP-GAN-based | **DP: PATE-CTGAN** | SmartNoise Synth method `patectgan`. |

## Training a synthesizer

1. Select the synthesizer from the list in Step 3.
2. Select **Train Synthesizer**.
3. For a DP method, enter the privacy budget epsilon (ε) when prompted.
4. For PATE-CTGAN, provide the additional teacher-sample-size setting requested by the notebook.
5. Wait for training/generation to finish. The synthetic dataset is displayed and saved in the dataset's `Results` folder.
6. Continue to the evaluation step.

## Differential privacy settings

Only the methods explicitly labelled **DP** in the list use the SmartNoise differential privacy synthesizers. Baseline: Identity, GaussianCopula, and WGP: CTGAN are not labelled as DP methods in the current notebook.

For DP methods:

- Epsilon (ε) is supplied by the user for synthesizer training.
- The notebook reports the total epsilon used, including any epsilon spent on DP range estimation during preprocessing.
- In the current implementation, AIM and PATE-CTGAN are configured with a delta value calculated from the training-set size (`δ ≤ 1/n²`, where `n` is the number of training records).
- MWEM is treated as pure epsilon-DP in the current implementation and is reported with `δ = 0`.
- DP synthesizer training is deliberately not seeded. The random seed selected earlier is used for evaluation, not to reproduce the DP noise.

These implementation details describe the current prototype and should be rechecked when the synthesizer code or dependencies are updated.

## Choosing a method

The wiki does not prescribe one universally best synthesizer. Compare methods on the same dataset using the fidelity, privacy, and utility reports, and interpret the results in light of the privacy requirements and intended use.

See [Evaluation overview](Evaluation-overview) and the individual report pages.