# Visualize precipitation data Puyehue

Interactive visualizations for precipitation data around the Puyehue, using data from SM2RAIN (Brocca et al. [^1]) and ERA5.

[^1]: [Brocca, L., Filippucci, P., Hahn, S., Ciabatta, L., Massari, C., Camici, S., Schüller, L., Bojkov, B., Wagner, W. (2019). SM2RAIN-ASCAT (2007-2018): global daily satellite rainfall from ASCAT soil moisture. Earth System Science Data, 11, 1583–1601, doi:10.5194/essd-11-1583-2019. https://doi.org/10.5194/essd-11-1583-2019.][https://doi.org/10.5194/essd-11-1583-2019]


## Download required datasets

* SM2RAIN: run the [`download-data.bsh`](download-data.bsh) script to retrieve the datasets from [the Zenodo repository](https://zenodo.org/records/10376109).
* ERA5: run the [`download-ERA5.ipynb`](notebooks/download-ERA5.ipynb) notebooks to retrieve monthly total precipitaion data from the Copernicus [Climate Data Store (CDS)](https://cds.climate.copernicus.eu). Data is also added to the repository, see the [`data`](./data) folder.

## Generate visualizations

Create an environment with all the required dependencies using [`pixi`](https://pixi.prefix.dev) and start Jupyter Lab:

```shell
pixi run jupyter-lab
```

Run the notebooks in the [`notebooks`](./notebooks) folder.
