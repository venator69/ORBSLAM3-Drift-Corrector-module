# ORB-SLAM3 Drift Corrector Module

Runtime drift prediction and correction for ORB-SLAM3, integrated into the tracking pipeline.

## Features

- **DriftStabilizer** — GRU-based drift predictor (ONNX-ready; heuristic fallback included), MPC pose correction, optional SAC meta-controller
- **Runtime CSV logging** — per-frame features, predictions, and corrections (`logs/drift_runtime_log.csv`)
- **YAML presets** — toggle loop closure and stabilizer via `Examples/RGB-D/presets/TUM{1,2}_lc_{on,off}_mpc_{on,off}.yaml`
- **CLI flag** — `--enable-sac` on `rgbd_tum` and `mono_tum` examples

## Configuration (settings YAML)

```yaml
loopClosing: 1
DriftStabilizer.enable: 1
DriftStabilizer.enable_csv_logging: 1
DriftStabilizer.enable_sac: 0
DriftStabilizer.sequence_length: 20
DriftStabilizer.base_correction_gain: 0.15
DriftStabilizer.csv_path: "logs/drift_runtime_log.csv"
```

## Build

Requires C++17 (see `CMakeLists.txt`). Build as usual:

```bash
./build.sh
```

## Run (TUM RGB-D example)

```bash
./Examples/RGB-D/rgbd_tum Vocabulary/ORBvoc.txt \
  Examples/RGB-D/presets/TUM1_lc_on_mpc_on.yaml \
  /path/to/sequence \
  Examples/RGB-D/associations/fr1_room.txt

# With SAC meta-controller:
./Examples/RGB-D/rgbd_tum ... --enable-sac
```

## Integration points

| File | Role |
|------|------|
| `src/DriftStabilizer.cc` | Predictor, MPC, SAC, CSV logger |
| `src/Tracking.cc` | Feature snapshots, pose correction after `Track()` |
| `src/System.cc` | YAML config load, `ConfigureDriftStabilizer()` API |
| `src/LocalMapping.cc` | Risk score influences local BA aggressiveness |
| `src/LoopClosing.cc` | `IsOptimizationBusy()` defers correction during GBA |

## Upstream

Based on [UZ-SLAMLab/ORB_SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3).
