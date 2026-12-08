# CDSE Copernicus DEM downloader

## Introduction

The aim of this project is to develop a light CDSE (Copernicus DataSpace Ecosystem) Copernicus DEM downloader tool to allow the Sen2Cor Users to search, access and download the Copernicus DEM at 30 m or 90 m, necessary for Sen2Cor standard processing.

Main functionalities:
- User Authentication, Token generation for CDSE Copernicus DEM data access and download;
- Searching the Copernicus DEM tiles covering Sentinel-2 MGRS tiles;
- Downloading the Copernicus DEM necessary files related to a given MGRS Sentinel-2 Tile;
(Tile_ID or SAFE format string name as command line or as a list within the txt file);
- Extracting and storing the retrieved files within the Sen2Cor DEM directory (to be given as input).


## Credentials

### Prerequisites

- A valid CDSE user account is required. Register at https://dataspace.copernicus.eu/.
- Login credentials consist of:
  - username (email address)
  - password
- To download Copernicus DEM, part of the Copernicus Contributing Missions (CCM) data, users must update their Copernicus Data Space Ecosystem (CDSE) user profile by:
  - enabling the option **"I am also interested in accessing Copernicus Contributing Missions data"**;
  - User Category: Public;
  - ticking **"Accept ESA-User license for the use of CCM data and CCM Data Access Restrictions"**.
  - the access to CCM datasets is usually granted within few hours
- These profile settings must be completed before Copernicus Contributing Missions (CCM) data can be downloaded.
  - If these settings are missing, the tool stops with the error `403 DAT-ZIP-608: Access forbidden`.

### Privacy Handling

- User will be prompted to insert username and password (once)
- Password is encrypted using RSA encryption and stored in credentials.yaml file
- The credentials.yaml file can then be reused for other runs of the tool by the same user
- Credentials can be deleted with the dedicated command line option (--reset)
- During a run, the decrypted credentials are kept in memory only, so the tool can re-authenticate automatically when a CDSE session reaches its 60-minute limit.

### CDSE Token generation

- Credentials are used to generate the CDSE token required for CDSE data download
- The CDSE access token has a validity time of 10 minutes; the tool refreshes it automatically (after ~9 minutes) using the refresh token
- A CDSE authentication session can be refreshed for a maximum of 60 minutes; before this limit (after ~55 minutes) the tool automatically opens a new session using the stored credentials
- Token renewal is checked before each DEM file download. The tool stops only if a new authentication with the stored credentials fails; in that case, check your credentials and reset them with `--reset` if needed.

## Installation and Configuration

### Prerequisites

- Python >=3.12 is supported.

- Clone repository into your local file system:

    ```bash
    git clone https://github.com/senbox-org/CDSE-Copernicus-DEM-downloader.git
    ```

- The Copernicus Sentinel-2 tiling system KML file is required. If it is not found in `./cdse-copernicus-dem-downloader/auxiliary`, the tool downloads and extracts it automatically at first run.
  - If the automatic download fails (e.g. no internet access or a proxy), download it manually from [Copernicus Sentinel-2 KML](https://sentiwiki.copernicus.eu/__attachments/a_69a662aa1cb30487acc66009f09b1dcfa9e4e32f92af1c3b2dd1fc8a3c011738/S2A_OPER_GIP_TILPAR_MPC__20151209T095117_V20150622T000000_21000101T000000_B00.zip), unzip it and
    place the `.kml` file in `./cdse-copernicus-dem-downloader/auxiliary`.

- For the installation of prerequisite dependencies you need to create a dedicated conda environment.
  - To do so, install [conda](https://docs.conda.io/projects/conda/en/stable/user-guide/install/index.html) or [miniconda](https://docs.conda.io/en/latest/miniconda.html), then run the following command to create the _cdse-copernicus-dem-downloader_ conda env

  ```bash
  conda env create -f environment.yml
  ```

- The cdse-copernicus-dem-downloader env is activated with:

    ```bash
    conda activate cdse-copernicus-dem-downloader
    ```
## Usage examples

Type:

```console
python cdse_copernicus_dem_downloader.py --help
```

The help menu is visualised:

```console
DEM Downloader Version: 1.2 Release Date: 08-December-2026.

options:
  -h, --help            show this help message and exit
  --config [CONFIG]     set the path to the Config file. If blank, read the parameters from the configuration/configuration.xml
  -r {30,90}, --resolution {30,90}
                        Set the (r)esolution of the DEM: 30 or 90 (m)
  -m {DTED,DGED}, --model {DTED,DGED}
                        Set the (m)odel of the DEM: DTED or DGED
  -d {2019_1,2019_2,2020_1,2020_2,2021_1,2021_2,2022_1,2023_1,2024_1}, --delivery_id {2019_1,2019_2,2020_1,2020_2,2021_1,2021_2,2022_1,2023_1,2024_1}
                        Set the (d)elivery_id of the DEM: 2019_1, 2019_2, 2020_1, 2020_2, 2021_1, 2021_2, 2022_1, 2023_1, 2024_1
  -o OUTPUT, --output OUTPUT
                        Set the (o)utput directory for storing the DEM. If blank, store into the Tool's Output_Dir
  -i INPUT, --input INPUT
                        Set the path for the (i)nput file containing the tiles list. If blank, read from the Tool's configuration/input_tiles.txt
  -t TILE, --tile TILE  Specify a single required MGRS (t)ile. e.g. 32UMA or Product (SAFE)
  --reset [RESET]       Reset credentials

```

The help menu returns the available options. The software can be operated via command line, or by filling the `configuration.xml`
 with the desired parameters. An example of a query using a command line is the following:

```console
python cdse_copernicus_dem_downloader.py -m DGED -r 90 -t 32UMA -o /Users/Sen2Cor/dem/CopernicusDEM90_DGED
```
This will retrieve  `(-m)` DGED-type DEM files at `(-r)` 90 m resolution that intersect the `(-t)` MGRS tile 32UMA and store them in the `(-o)` indicated output directory.

Another example using a txt file that contains a list of MGRS tile identifiers or product filename (SAFE):
```console
S2A_MSIL1C_20240712T102601_N0510_R108_T32UMA_20240712T154912.SAFE # Frankfurt, Germany, SAFE format
32UMA # Same as the first one but just the tile_id
31TCJ # Toulouse, France
32TNS
32UME
```
```console
python cdse_copernicus_dem_downloader.py -m DGED -r 90 -i /Users/…/input_tiles.txt -o /Users/…/Sen2Cor/dem/CopernicusDEM90_DGED
```
This will retrieve  (-m) DGED type DEM files at (-r) 90 m resolution that intersect the MGRS tiles listed in the (-i) indicated file and store them in the (-o) indicated output directory.


### Configuration file (xml)

```console
<?xml version="1.0" encoding="UTF-8"?>
<DEM_DOWNLOADER_CONFIGURATION_FILE xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="configuration.xsd">
    <DEM_Option>
        <!-- Collection, Resolution and Elevation Model will determine the server path for the DEM Retrieval-->
        <!-- Default is COP-DEM-90-DGED-->
        <Collection>CCM</Collection>
        <Delivery_Id>2024_1</Delivery_Id>
        <Resolution>90</Resolution>
        <Elevation_Model>DGED</Elevation_Model>
         <!-- Full path to the list of tiles. Tool's Input_Tiles.txt is used if DEFAULT-->
         <Tiles_Input_File>DEFAULT</Tiles_Input_File>
        <!-- Full path to the Sen2Cor DEM Directory. Tool's Output_Dir is used if DEFAULT-->
        <DEM_Output_Directory>DEFAULT</DEM_Output_Directory>
    </DEM_Option>
</DEM_DOWNLOADER_CONFIGURATION_FILE>
```
Once the configuration file is filled with the preferred parameters, specify in the prompt the path of the configuration.xml:

```console
python cdse_copernicus_dem_downloader.py --config /user/…/configuration.xml
```

### Parameters priorities

--config has the priority to the other options. If --config is specified within the command line, the other parameters are skipped.

If –-config is not followed by the path of a configuration.xml file, the default configuration.xml file located in the /configuration directory is used.

-t has priority on -i.

In case neither -t or -i are specified, the default input_tile.txt located in the /configuration directory is used.

A more complete CDSE DEM Downloader Quick User Guide is available at the following link: [Quick User Guide](https://step.esa.int/thirdparties/sen2cor/2.12.0/docs/CDSE_DEM_Downloader_v1_3.pdf)

### Credentials
User is prompted to insert username and password (one time):

```console
[log-info] Retrieval of public and private keys
Enter your username: xxxx
Enter your password:
Re-enter your password:
[log-info] Password has been stored in credentials.yaml for username xxxx
```

### Resuming and duplicate handling

- DEM files already present in the output directory are not downloaded again. The tool keeps a filename/product-id mapping in `auxiliary/dict_filename_dem_id.json`, which is updated after each tile and on exit.
- DEM files shared by adjacent tiles are downloaded only once per run.
- Downloads are written to a temporary `.part` file and the zip archive is removed after extraction, so an interrupted run leaves no corrupted files.
- The tool exits with code 1 if any tile could not be processed, and lists the skipped tiles.

## Important Note for Sen2Cor Users

Sen2Cor Toolbox v2.13.02 (and previous versions) supports CDSE-DGED DEM types. CDSE-DTED DEM types are not supported.

## Useful Links

- Information on the Copernicus Digital Elevation Model:
[Copernicus Digital Elevation Model Website](https://spacedata.copernicus.eu/collections/copernicus-digital-elevation-model);

- Information on the Copernicus DataSpace Ecosystem (CDSE):
[CDSE Website](https://documentation.dataspace.copernicus.eu/Home.html);

- Information on the APIs services provided by CDSE:
[CDSE APIs Reference Page](https://documentation.dataspace.copernicus.eu/APIs.html);

- To report bugs, or for further questions, please visit the ESA STEP Forum page dedicated to Sen2Cor:
[Sen2Cor SNAP Forum](https://forum.step.esa.int/c/optical-toolbox/sen2cor/).
