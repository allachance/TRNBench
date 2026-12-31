# TRNBench

Compares how fast different computers run TRNSYS. It runs four decks with the same simulation time and timestep, each adding one thing:

- `empty`: control cards only, the cost of TRNSYS itself
- `basic`: a small air system with a fan, a furnace, a duct and a humidity calculation
- `plot`: the `basic` system and an online plot with 10 variables (5 per axis)
- `printer`: the `basic` system and a printer writing the same 10 variables every timestep

Subtract `empty` from `basic` to get the cost of the components, and `basic` from `plot` or `printer` to get the cost of plotting or printing.

Each deck runs in batches of 1, 2, 4, 8, 16, 32 and 64 simulations. It repeats the whole sweep 3 times and saves the timings to a CSV.

## Results

Average time in seconds for a whole batch to finish, for each batch size. Lower is better. C/T is cores/threads.

### empty

| CPU                 |  C/T |      1 |      2 |      4 |      8 |     16 |     32 |     64 |
| ------------------- | ---: | -----: | -----: | -----: | -----: | -----: | -----: | -----: |
| AMD Ryzen 7 9800X3D | 8/16 | 1.12 s | 1.18 s | 1.39 s | 1.78 s | 2.72 s | 4.95 s | 9.95 s |

### basic

| CPU                 |  C/T |      1 |      2 |      4 |      8 |     16 |     32 |      64 |
| ------------------- | ---: | -----: | -----: | -----: | -----: | -----: | -----: | ------: |
| AMD Ryzen 7 9800X3D | 8/16 | 1.67 s | 1.74 s | 1.88 s | 2.63 s | 3.81 s | 7.17 s | 13.58 s |

### plot

| CPU                 |  C/T |      1 |      2 |      4 |       8 |      16 |      32 |       64 |
| ------------------- | ---: | -----: | -----: | -----: | ------: | ------: | ------: | -------: |
| AMD Ryzen 7 9800X3D | 8/16 | 3.33 s | 3.75 s | 8.46 s | 19.06 s | 40.08 s | 93.62 s | 213.84 s |

### printer

| CPU                 |  C/T |      1 |      2 |      4 |      8 |     16 |     32 |      64 |
| ------------------- | ---: | -----: | -----: | -----: | -----: | -----: | -----: | ------: |
| AMD Ryzen 7 9800X3D | 8/16 | 1.97 s | 2.06 s | 2.21 s | 2.61 s | 4.37 s | 8.36 s | 16.31 s |

## Requirements

- Windows x64
- TRNSYS 18, installed in `C:\TRNSYS18`

## Run it

```powershell
git clone https://github.com/allachance/TRNBench.git
cd TRNBench
uv run trnbench
```

### Option

| Option     | Default                                | Meaning                                  |
| ---------- | -------------------------------------- | ---------------------------------------- |
| `--counts` | `1 2 4 8 16 32 64`                     | Batch sizes to run                       |
| `--reps`   | `3`                                    | Number of times to repeat the sweep      |
| `--decks`  | all                                    | Deck names, without `.dck`               |
| `--out`    | `results/<hostname>-<date>-<time>.csv` | New CSV to write; must not already exist |
