# Data for "Robust and Authenticated Federated Few-Shot Defence Against Unseen Sybil Attacks"

Rohit Kumar (CMR University and Indian Institute of Technology Kharagpur) and Chittaranjan Mandal (Indian Institute of Technology Kharagpur).

This record holds the per-beacon feature files of every simulation run used in the paper, the result files behind its tables and figures, and the scenario of the simulation. The simulation is a road network of Indiranagar, Bengaluru, simulated with OMNeT++, Veins and SUMO. Four Road Side Unit (RSU) zones (A to D) receive the beacons of 788 vehicles, and three Sybil attack types of our own design are injected.

## Where the files are

The data files are attached to the GitHub release [v1.0](../../releases/tag/v1.0). The archived copy of this data is on Zenodo with the DOI [10.5281/zenodo.24780253](https://doi.org/10.5281/zenodo.24780253).

## Files

| File | Content |
|---|---|
| `features_reference.zip` | Reference run: seed 0, 20 percent attackers, clean radio |
| `features_seed1.zip`, `features_seed2.zip` | Reference settings with simulation seeds 1 and 2 |
| `features_attackers10.zip`, `features_attackers30.zip` | 10 and 30 percent attackers |
| `features_sparse.zip` | Sparser traffic variant |
| `features_byz25.zip` | RSU D runs in Byzantine mode and sends corrupted prototypes in the simulation (`Byzantine_25pct`) |
| `features_spoof85.zip` | SA_CRD attackers adapt their transmit power (blend 0.85, noise 1 m) so that their RSSI matches the claimed position |
| `features_noisy.zip`, `features_noisy_seed1.zip`, `features_noisy_seed2.zip` | Realistic noise: GPS noise 2 m, RSSI noise 4 dB, beacon loss 10 percent; seeds 0, 1 and 2 |
| `features_adaptive_noisy.zip` | Realistic noise together with the power spoofing of `spoof85` |
| `features_gps_only.zip`, `features_rssi_only.zip`, `features_loss_only.zip` | One noise source at a time |
| `results_reference_fed_train.zip` | Result files (JSON) of every experiment on the reference run and on the public datasets |
| `results_runs_fed_train.zip` | Result files (JSON) of the experiments on the other runs |
| `scenario.zip` | SUMO network, routes and configuration, zone definition, OMNeT++ `omnetpp.ini` and `Scenario.ned` |

Each `features_*.zip` holds four CSV files, `zone_A_features.csv` to `zone_D_features.csv`, one row per received beacon.

## Columns of the feature files

| Column | Meaning |
|---|---|
| `timestamp` | Simulation time of reception (s) |
| `zone_id` | Receiving RSU zone (A to D) |
| `sender_id` | Identity in the beacon; Sybil identities are pseudonyms of an attacking vehicle |
| `speed`, `heading`, `accel` | Claimed speed (m/s), heading (degrees) and acceleration (m/s^2) |
| `pos_x`, `pos_y` | Claimed position (m) |
| `pos_error`, `speed_delta`, `heading_delta`, `displacement_error`, `trajectory_deviation`, `accel_consistency` | Plausibility and consistency features computed by the RSU from consecutive beacons of one identity |
| `rssi`, `rssi_expected`, `rssi_delta` | Measured RSSI, RSSI expected from the claimed position (dBm) and their difference |
| `tx_frequency` | Beacon rate of the identity (Hz) |
| `label` | 0 normal, 1 SA_RND, 2 SA_TRJ, 3 SA_CRD |

The paper defines the features, the attack types and the train and test split by vehicle.

## Not included

The raw OMNeT++ vector and scalar files (several GB) are not included. The public VeReMi Extension and VeReMi NextGen datasets used in the paper are available from their own sources.

## Licence

The data in this record are released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0). The road network in `scenario.zip` is derived from OpenStreetMap data, (c) OpenStreetMap contributors, available under the Open Database Licence (ODbL).
