# Forest Fire Dataset Preparation

This repository contains two Jupyter notebooks for preparing a labeled forest-fire dataset from satellite fire detections in Nepal. The notebooks enrich detected-fire records with historical weather data and construct candidate no-fire records. **The repository currently contains data-preparation work only; it does not include model training, evaluation, or prediction code.**

## Notebooks

- [`first_half_of_original_dataset.ipynb`](first_half_of_original_dataset.ipynb) — processes the first 3,430 fire records, builds no-fire samples, and combines them with the second-half no-fire data.
- [`second_half_of_original_dataset.ipynb`](second_half_of_original_dataset.ipynb) — processes the second 3,430 fire records and builds no-fire samples.

## Workflow

For each fire record, the notebooks request daily historical weather from the [Open-Meteo Archive API](https://open-meteo.com/en/docs/historical-weather-api). They derive temperature and relative humidity as the mean of the daily maximum and minimum, and collect maximum wind speed and total precipitation. A candidate no-fire sample uses the same coordinates and a timestamp two days before the corresponding fire detection, with weather retrieved for that date.

Fire records receive `Fire = 1`; generated no-fire records receive `Fire = 0`. For the generated no-fire rows, `brightness`, `frp`, `confidence`, and `bright_t31` are synthetic random values sampled within ranges set in the notebooks (with NumPy seed `42`). They are not satellite measurements. The first-half notebook also drops several source columns and concatenates fire and no-fire rows into `final_df` in memory.

## Inputs and outputs

The notebooks expect source CSVs that are **not included in this repository**. They use Google Colab paths under `/content/`, including:

- `forest_fire_first_half.csv`
- `forest_fire_second_half.csv`
- `no_fire_dataset_with_synthetic_values_second_half.csv` (read by the first-half notebook when combining no-fire records)

Notebook cells write intermediate CSVs such as `forest_fire_with_weather.csv`, `no_fire_dataset.csv`, and `no_fire_dataset_with_synthetic_values.csv` to the current working directory. These generated files are also not committed. The first-half notebook references an externally prepared second-half no-fire CSV; the repository does not contain that artifact or instructions to create its expected filename. Its last cell is incomplete (`df3 = pd.`), and the combined labeled `final_df` is not exported to a final CSV in the committed notebook.

## Running the notebooks

Open the notebooks in Jupyter or Google Colab, upload the required source CSVs to `/content/` (or update the input paths), then run the cells in order. The notebooks require Python packages `pandas`, `numpy`, `requests`, and `tqdm`. Network access is required for Open-Meteo requests. The existing per-row requests may take a long time; timeouts and missing API data can result in skipped or incomplete records, so inspect missing values and row counts before using any generated data.

## Data considerations

The no-fire label is constructed by shifting the detection time by two days, not verified against an independent fire-absence dataset. In addition, four no-fire fire-detection features are synthetic. Treat this dataset as exploratory/preparatory rather than as validated ground truth, and document these assumptions in any downstream model or analysis.