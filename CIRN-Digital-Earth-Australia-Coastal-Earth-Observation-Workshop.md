![](https://raw.githubusercontent.com/GeoscienceAustralia/dea-notebooks/stable/Supplementary_data/dea_logo_wide.jpg)

# CIRN Coastal Earth Observation Workshop
```
Stephen Sagar - Assistant Director, Coastal & Aquatic Earth Observation Science  
Robbi Bishop-Taylor - Coastal Earth Observation Scientist
```

## Prior to the workshop: register for the DEA Sandbox

We will be using the [Digital Earth Australia Sandbox](https://knowledge.dea.ga.gov.au/guides/setup/Sandbox/sandbox/) analysis environment for this workshop. The DEA Sandbox is an interactive Python-based coding environment with access to petabytes of satellite data across Australia and pre-installed scientific Python packages for EO analysis.

1. Please follow the guide here to **register for the DEA Sandbox** before the Tuesday morning workshop:
https://knowledge.dea.ga.gov.au/guides/setup/Sandbox/sandbox/#register

    ![](https://knowledge.dea.ga.gov.au/_images/sandbox_signup.jpg)

> [!IMPORTANT]
> Once you have registered, **email <a href="mailto:Robbi.BishopTaylor@ga.gov.au">Robbi.BishopTaylor@ga.gov.au</a> if you would like to be granted access to larger 120 gb RAM, 16 CPUs resources during the workshop!** 
> * Additional Sandbox resources are provided for the purposes of this workshop for a period of six weeks
> * After six weeks (30th November 2024), access will revert to the default provisions
> * When you have finished using the DEA Sandbox, **please shut down your server** by clicking the `File` menu, then `Hub control panel` then `Stop my server`.
<br>

## Getting started with `eo-tides`

<img align="right" width="200" src="https://raw.githubusercontent.com/GeoscienceAustralia/eo-tides/refs/heads/main/docs/assets/eo-tides-logo-256.png" alt="eo-tides logo" style="margin-right: 40px;">

[`eo-tides` is a new coastal remote sensing Python package](https://geoscienceaustralia.github.io/eo-tides/) that provides parallelized tools for integrating satellite Earth observation data with tide modelling. `eo-tides` combines advanced tide modelling functionality from the [`pyTMD`](https://pytmd.readthedocs.io/en/latest/) package with [`pandas`](https://pandas.pydata.org/docs/index.html), [`xarray`](https://docs.xarray.dev/en/stable/) and [`odc-geo`](https://odc-geo.readthedocs.io/en/latest/), providing a suite of flexible tools for efficient analysis of coastal and ocean Earth observation data – from regional, continental, to global scale.

These tools can be applied to petabytes of freely available satellite data (e.g. from [Digital Earth Australia](https://knowledge.dea.ga.gov.au/) or [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/)) loaded via Open Data Cube's [`odc-stac`](https://odc-stac.readthedocs.io/en/latest/) or [`datacube`](https://opendatacube.readthedocs.io/en/latest/) packages, supporting coastal and ocean earth observation analysis for any time period or location globally.

Follow the instructions below to get started with `eo-tides` on the DEA Sandbox:

### Setting up `eo-tides` on the DEA Sandbox

1. Log into the DEA Sandbox (https://app.sandbox.dea.ga.gov.au/):

    ![image](https://github.com/user-attachments/assets/4301cf0e-f073-4ad9-a259-9dd0d151709b)

2. Start up a server - select "4XL environment for coastal modelling workshop" if you emailed about extra access; otherwise "Default Environment":

    <img src="https://github.com/user-attachments/assets/736248ec-9be0-481c-8b5b-e9394c052517" width="500">
    <br>
    <br>

3. Press "Start" and wait for your server to launch. **This may take several minutes.**

    <img src="https://github.com/user-attachments/assets/0701a607-ba10-4cae-9438-85d5e9581e7b" width="500">
    <br>
    <br>

4. After a few minutes, your Sandbox will launch and you should see the screen below. On the left is a file browser that you can use to navigate the Sandbox. On the right is a window where we will run interactive "Jupyter Notebook" code examples ([for more information, see here](https://knowledge.dea.ga.gov.au/guides/setup/Sandbox/sandbox/#navigate)).

    ![image](https://github.com/user-attachments/assets/bcebf9c1-d9eb-43bf-a272-5ab4ccef1ea3)

5. On the top-left, you will see a **blue "New launcher" button**. Click this, and then click **"Start a new terminal session"**

    ![image](https://github.com/user-attachments/assets/06a5414e-c9b1-4252-833f-a96ad2693d43)
    ![image](https://github.com/user-attachments/assets/28bec53b-ee31-4e6f-9382-a2f5efbf7995)

6. The `eo-tides` code and examples live on Github here (https://github.com/GeoscienceAustralia/eo-tides). Our first step is to get a copy of `eo-tides` inside the DEA Sandbox so we can run it interactively.
The commands below will create a "clone" of the `eo-tides` repository, and then install `eo-tides` as a Python package so we can use it:

    Clone `eo-tides` into a new `CIRN/eo-tides/` directory:
    ```
    git clone https://github.com/GeoscienceAustralia/eo-tides.git CIRN/eo-tides
    ```
    And now install `eo-tides`:
    ```
    pip install eo-tides
    ```
    We are now ready to get started!
    <br>
    <br>

### Launching our first Jupyter Notebook

1. Using the file browser menu on the left, navigate to `CIRN > eo-tides > docs > notebooks`. You will see a list of "Jupyter Notebook" files:

    ![image](https://github.com/user-attachments/assets/7982774c-18df-4ff7-a24f-9fe8cdd3c4d0)

2. Double click on `Model_tides.ipynb` to launch our first Jupyter Notebook:
    
    <img src="https://github.com/user-attachments/assets/a8ea3793-f131-4415-8993-3d3e0c6c7517" width="800">

3. Jupyter Notebooks are interactive code examples that contain a mixture of static documentation text, and interactive code. To interact with the notebook, click on any cell, then either click the "play" button above to run the code, or _shift-enter_ on your keyboard.

    <img src="https://github.com/user-attachments/assets/2873afa0-6660-446d-a605-5a028de45b55" width="800">
    <br>
    <br>

    The `[ ]:` symbol to the left of each Code cell describes the state of the cell:

    * `[ ]:` means that the cell has not been run yet.
    * `[*]:` means that the cell is currently running.
    * `[1]:` means that the cell has finished running and was the first cell run.

4. By default, our Jupyter Notebook comes with outputs from the previous run included in the file. As a first step, we're going to **restart and clear our notebook** so we can start from fresh. Click `Kernel` in the file menu up the top-left, then click `Restart Kernel and clear all outputs of all cells`. This will restart the notebook and clear all our outputs.

    ![image](https://github.com/user-attachments/assets/dd5606df-1414-4251-8770-86e9289f5184)


> [!TIP]
> If you ever get stuck, you can restart your Jupyter Notebook by running `Kernel > Restart Kernel and clear all outputs of all cells` at any time.

## Modelling tides with `eo-tides`

This workshop session will demonstrate how to use the [`model_tides`](https://geoscienceaustralia.github.io/eo-tides/api/#eo_tides.model.model_tides) function from the [`eo_tides.model`](https://geoscienceaustralia.github.io/eo-tides/api/#eo_tides.model) module to **model tide heights at multiple coordinates or time steps, using one or multiple ocean tide models**. 
The `model_tides` function supports tide modelling based on a wide range of ocean tide models using a single line of code, parallelising this modelling where possible and returning data in a standardised `pandas.Dataframe` format.
The `model_tides` function can be used independently of Earth observation (EO) data, e.g. for any application where you need to generate a time series of tide heights.
However, it also underpins the more complex EO-related functions demonstrated in [Combining tides with satellite data](https://geoscienceaustralia.github.io/eo-tides/notebooks/Satellite_data/).

Getting started:

1. **Important: the first step in an `eo-tides` analysis is to [download and set up tide models.](https://geoscienceaustralia.github.io/eo-tides/setup/)** We have set up the DEA Sandbox with some models for you, but we still need to tell `eo-tides` where these files are located. In the code cell below, update the code from `directory = "../../tests/data/tide_models/"` to:
    ```
    directory = "/var/share/tide_models/"
    ```

    ![image](https://github.com/user-attachments/assets/fc16b699-0343-4de2-b179-3721a095b041)

2. We've now set up the notebook ready to run. Follow along with the workshop presenter, running each cell one-by-one (using the "play" button or _shift-enter_) as instructed.

## Combining tide modelling with free and open satellite imagery

Open satellite data repositories like [Digital Earth Australia](https://knowledge.dea.ga.gov.au/), [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/) and [Element84 Earth Search](https://www.element84.com/earth-search/) and global metadata standards like [SpatioTemporal Asset Catalogue](https://knowledge.dea.ga.gov.au/guides/setup/gis/stac/) make it easier than ever to load satellite data for anywhere on the planet. Combining this satellite data with tide modelling can be a powerful approach for correcting coastal imagery and for better understanding coastal processes captured by EO data. 

This workshop session will demonstrate **how to load free and open satellite data for anywhere on the planet using `odc-stac`**, and then **combine that satellite data with tide modelling** using the [`tag_tides`](https://geoscienceaustralia.github.io/eo-tides/api/#eo_tides.eo.tag_tides) and [`pixel_tides`](https://geoscienceaustralia.github.io/eo-tides/api/#eo_tides.eo.pixel_tides) functions from [`eo_tides.eo`](https://geoscienceaustralia.github.io/eo-tides/api/#eo_tides.eo). These functions allow you to model the height of the tide at the exact moment of satellite image acquisition, and analyse satellite EO data by tidal conditions - for example, filter your data to satellite imagery collected during specific tidal stages (e.g. low or high tide).

Getting started:

1. In the file browser menu, double-click on `Satellite_data.ipynb` to launch our second Jupyter Notebook:
   
    ![image](https://github.com/user-attachments/assets/cf71065d-b02b-4a1c-a701-7cabc5196bac)

2. Perform a `Kernel > Restart Kernel and clear all outputs of all cells` to clear the notebook for a fresh start

3. As in the previous example, to access our tide models we first need to update the code under "Getting started" from `directory = "../../tests/data/tide_models/"` to:
    ```
    directory = "/var/share/tide_models/"
    ```

4. We've now set up the notebook ready to run. Follow along with the workshop presenter, running each cell one-by-one (using the "play" button or _shift-enter_) as instructed.

## Tide statistics and biases in coastal EO imagery

Complex interactions between temporal tide dynamics and the regular mid-morning overpass timing of sun-synchronous sensors like Landsat or Sentinel-2 mean that satellites often does not observe the entire tidal cycle. 
Biases in satellite coverage of the tidal cycle can mean that tidal extremes (e.g. the lowest or highest tides at a location) may either never be captured by satellites, or be over-represented in the satellite EO record. 
Local tide dynamics can cause these biases to vary greatly both through time and spatially, making it challenging to consistently analyse and compare coastal processes consistently - particularly for large-scale regional or global analyses.

To ensure that coastal EO analyses are not inadvertently affected by tide biases, it is important to compare how well the tides observed by satellites match the full range of tides at a location. This session will demonstrate how to use the [`tide_stats`](https://geoscienceaustralia.github.io/eo-tides/api/#eo_tides.stats..tide_stats) and  [`pixel_stats`](https://geoscienceaustralia.github.io/eo-tides/api/#eo_tides.stats.pixel_stats) functions from [`eo_tides.stats`](https://geoscienceaustralia.github.io/eo-tides/api/#eo_tides.stats) to **calculate local tide statistics and identify biases caused by interactions between tidal processes and satellite orbits.**

Getting started:

1. In the file browser menu, double-click on `Tide_statistics.ipynb` to launch our third Jupyter Notebook:
   
    ![image](https://github.com/user-attachments/assets/1efcf6f0-bc47-4758-9364-9bb8ee290066)

2. Perform a `Kernel > Restart Kernel and clear all outputs of all cells` to clear the notebook for a fresh start

3. As in the previous example, to access our tide models we first need to update the code under "Getting started" from `directory = "../../tests/data/tide_models/"` to:
    ```
    directory = "/var/share/tide_models/"
    ```

4. We've now set up the notebook ready to run. Follow along with the workshop presenter, running each cell one-by-one (using the "play" button or _shift-enter_) as instructed.

## Putting it all together: Intertidal mapping case study

The intertidal zone (i.e. the land along the coast that is periodically inundated by the tide) support important ecological habitats (e.g. sandy beaches and shores, tidal flats and rocky shores and reefs), and provide many valuable benefits such as storm surge protection, carbon storage and natural resources for recreational and commercial use. However, intertidal zones are faced with increasing threats from coastal erosion, land reclamation (e.g. port construction), and sea level rise. Accurate mapping data describing the spatial extents of the intertidal zone are essential for managing these environments, and predicting when and where these threats will have the greatest impact. However, the intertidal zone is challenging and expensive to map at large scale using intensive manual survey methods - particularly across large coastal regions.

Freely available satellite EO data provides a powerful and cost-effective tool for mapping the intertidal zone at regional, national scale or global scale. This session will **demonstrate a simple intertidal mapping workflow that combines free and open Landsat satellite data with tide modelling from `eo-tides`.** This workflow can be adapted to explore different tidal conditions, study areas or sensors.

Getting started:

1. In the file browser menu, double-click on `Case_study_intertidal.ipynb` to launch our fourth Jupyter Notebook:
   
    ![image](https://github.com/user-attachments/assets/e42f79c6-ad1e-4cd8-9752-c5999e74e3b9)

2. Perform a `Kernel > Restart Kernel and clear all outputs of all cells` to clear the notebook for a fresh start

3. As in the previous example, to access our tide models we first need to update the code under "Getting started" from `directory = "../../tests/data/tide_models/"` to:
    ```
    directory = "/var/share/tide_models/"
    ```

4. In this more complex case study example, we also have some additional configurable parameters under **Analysis parameters**. **However, don't change these parameters on your first run** - we can return and change them once we have finished running the notebook from start to finish!

    ![image](https://github.com/user-attachments/assets/65527eeb-183c-47bf-bd90-a9f94e90ef61)

5. We've now set up the notebook ready to run. Follow along with the workshop presenter, running each cell one-by-one (using the "play" button or _shift-enter_) as instructed.

6. Once you have finished running the notebook, you can download the `intertidal_map.tif` intertidal map classification we generated to your PC so that you can explore it in a GIS software like QGIS. Right-click on `intertidal_map.tif` in the file browser menu on the left of the DEA Sandbox, and click "Download":

    ![image](https://github.com/user-attachments/assets/fc3defb0-f06b-45e5-a5ce-7722bfdbfdf8)

> [!TIP]
> If you would like to try running this or any other Jupyter Notebook outside of Australia, you can find global-coverage EOT20 tide model data at the following location:
```
directory = "/var/share/tide_models/global/"
```
<br>



## Possible extension: DEA Intertidal intertidal DEM generation

1. Clone DEA Intertidal repo:
```
git clone https://github.com/GeoscienceAustralia/dea-intertidal.git CIRN/dea-intertidal
```

2. Launch and run `CIRN/dea-intertidal/notebooks/Intertidal_elevation_stac.ipynb` Jupyter Notebook

3. Choose a location on the interactive map (< 500 km2 recommended)

4. Follow the remainder of the notebook instructions to generate an intertidal DEM!

![image](https://github.com/user-attachments/assets/2cf3f235-a160-4eab-9f6c-8a9291f5db54)




