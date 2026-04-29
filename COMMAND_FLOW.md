# v15.3 command flow

After uploading and unzipping this standalone package inside `~/scratch/Neuro_Symbolic_GRAND`:

```bash
cd ~/scratch/Neuro_Symbolic_GRAND
bash scripts/bootstrap_fir_env.sh "$PWD"
source scripts/activate_fir_env.sh
python -m pip install -e . --no-deps

python scripts/check_package_version.py
python scripts/check_runtime_deps.py
python scripts/check_config.py configs/fir_hybrid_bp_nsg_full_v15.yaml
python scripts/check_channel_models.py --config configs/fir_hybrid_bp_nsg_full_v15.yaml --profiles AWGN CDL_C
```

Run selftest and smoke first. They are safe to submit in parallel:

```bash
sbatch slurm/fir_hybrid_bp_nsg_v15_selftest.sbatch
sbatch slurm/fir_hybrid_bp_nsg_v15_smoke.sbatch
```

Then run full generation:

```bash
sbatch slurm/fir_hybrid_bp_nsg_v15_generate.sbatch
```

After generation finishes, inspect the dataset probe. In v15.3, also check that the CDL-C share is no longer tiny.

Then run training:

```bash
sbatch slurm/fir_hybrid_bp_nsg_v15_train.sbatch
```

Do not run full evaluation until the v15.3 training curve is inspected. The goal is no v15.2-style validation-loss blow-up after epoch 1.

After training is accepted, run resumable evaluation:

```bash
sbatch slurm/fir_hybrid_bp_nsg_v15_evaluate_report_resume.sbatch
```

If wall-time hits, submit the same evaluation slurm again.
