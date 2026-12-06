# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Classification code for the IROS 2022 paper *Learning to Singulate Layers of Cloth using Tactile Feedback* (Tirumala et al.). A ReSkin magnetometer skin on a gripper fingertip gives 15 values per sample (5 magnetometers x Bx,By,Bz); a classical classifier (kNN in the paper, k=10 distance-weighted) predicts how many cloth layers {0,1,2,3} the closed gripper holds. The robot-control code lives in a separate repo (sashank-tirumala/cloth_reskin_ros); this repo is only the offline classifier.

## Layout

- `scripts/reskin_classify.py` — entry point. `HEAD`, `RESKIN_EXP`, `CLASSES` (hardcoded at the top, `/data/seita/tactile_cloth/finetune_noisymanual_clean/{0cloth_norub_auto_robot,1cloth-openloop,2cloth-openloop,3cloth-openloop}`) point at the dataset. `--method knn|rf|lr|svm`, `--n_folds N` (random 80/20 split by *episode* per fold, reports mean balanced accuracy and averaged confusion matrix), `--train_all` (fit on everything, dump `results/clf_*.joblib` and `results/scaler_*.joblib`, then exit), `--seed`.
- `scripts/reskin_utils.py` — data loading: each episode dir has `reskin_data_cmd.csv`; columns `[:-2]` are features, column `-2` is label (minus 1). StandardScaler fit on train only. Plot helpers are debugging only.
- `results/` — output dir (gitignored contents); script must be run from the repo root.

## Run

```bash
pip install scikit-learn matplotlib opencv-python   # python 3.8
python scripts/reskin_classify.py --method knn --n_folds 100   # paper: 0.84 +/- 0.06
python scripts/reskin_classify.py --method knn --train_all
```

Dataset: `finetune_noisymanual_clean.tar.gz` (4.9 GB, Google Drive id `1UEbsFz4v04cDbgAH9a4J8-sZPPXos02z`); only the `reskin_data_cmd.csv` files are needed (the bulk is rosbags/videos).

## Docker (replication)

- `Dockerfile` — two stages: `data` stage runs `docker/fetch_data.sh`, which streams the tarball through `tar` keeping only `reskin_data_cmd.csv`/`config.yaml`, into `/data/seita/tactile_cloth` (the upstream hardcoded path, so no source edits). Runtime stage: `python:3.8-slim`, numpy 1.22 / scikit-learn 1.0.2 / opencv-python-headless.
- `docker/run_demo.sh` (default CMD) — 100-fold kNN evaluation, `--train_all` export, then `docker/load_and_predict.py` reloads the joblib model and classifies one episode per class; prints `[demo] RESULT: PASS|FAIL`. Env: `DEMO_FOLDS`, `DEMO_METHOD`, `DEMO_MIN_ACC`.

```bash
docker build --progress=plain -t osrr/danieltakeshi__cloth_reskin:demo .
docker run --rm --name osrr_cloth_reskin osrr/danieltakeshi__cloth_reskin:demo
```

CPU only; no GPU, no ROS.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/danieltakeshi__cloth_reskin:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/danieltakeshi__cloth_reskin:demo osrr/danieltakeshi__cloth_reskin:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
