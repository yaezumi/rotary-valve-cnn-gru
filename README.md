# Rotary valve multisensor CNN-GRU research package

Code, archived models and measured bench records for **Multisensor 1D-CNN-GRU Jamming Detection and Autonomous Recovery in a Rotary Fertilizer Dosing Valve**, by Kristel Torres, Stephano Gallegos and Sergio Gonzales (UPC, Peru).

## Download and reproduce

1. Download `research_bundle.zip` from this repository and extract it into an empty directory. This ZIP preserves the source folder structure, including binary models and the recorded CSV files.
2. Read the extracted `README.md` and `docs/REPRODUCIBILITY.md` before running anything.
3. Install `requirements-inference.txt` in a Python 3.12 virtual environment.
4. Run `python scripts/replay_model.py --session observation` from the extracted directory. Repeat for `automatic_a1` and `automatic_a2`.

The archive includes deployment/main.py, the Arduino MCU sketch, training and fine-tuning scripts, normalization, the matched Keras/LiteRT models, desktop HMI sources, and the observation/automatic bench records. `SHA256.json` inside the archive checks each supplied file. The outer `SHA256.txt` checks the archive download.

## Verified replay

The portable script checked all 67,825 recorded four-head prediction vectors (18,050 observation, 25,770 A1 and 24,005 A2). All matched within 0.00015, with maximum absolute discrepancy about 0.000051, consistent with CSV rounding. See `docs/portable_replay_check.json` in the archive.

The final observation benchmark uses 95 turns and operator jam marks: TP27, FP9, FN5, TN54. Automatic recovery flags describe controller-accepted mechanical return, rather than independently weighed fertilizer discharge. A3 remains descriptive and is excluded from replay/timing validation. The complete base-training raw recordings and mechanical/electrical CAD are not included.

## Project status and reuse

The manuscript is in preparation. This repository does not imply journal acceptance. No open-source license is asserted. Copyright remains with the respective authors. Author portraits, the manuscript PDF, and private funding/copyright forms are excluded.

The original deployment application can move hardware. The replay script operates offline and sends no motor commands. Follow the extracted documentation before physical deployment.
