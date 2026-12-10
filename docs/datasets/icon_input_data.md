# ICON Input Data

There are different types of data sets available for ICON:

- Testing input data for CI / testing
- General input data for use cases / production runs
- Reference data (observations, reanalysis, satellite, other models)

## Santis

On Säntis, all ICON input and reference data is collected in the project `cws01`.
All data in `cws01` is readable for every user on Säntis. Only members of the `cws01`
group can add data.

```shell
/capstor/store/cscs/userlab/cws01/
```

### Directory Tree

!!! warning "Work in Progress"

    The directory tree below outlines the current structure. It is subject to change
    and non-exhaustive. If you find data that is in the wrong place, or if you
    want to have your data added to the project, please contact
    [Michael Jähn :material-open-in-new:](https://c2sm.ethz.ch/the-center/people/person-detail.html?persid=286091){:target="_blank"}. 

```text
/capstor/store/cscs/userlab/cws01/
├── ci/                                      # CI
│   ├── ci-python-image/                     # Squashfs file for Python environment
│   ├── python_image_*/                      # Versioned Python environment images
│   ├── reference_data -> ../pool/data/ICON/buildbot_data/ref/  # Reference data (hashed)
│   └── testing-input-data/                  # Input data for CI (git lfs repo)
├── icon-model/                              # Shared ICON builds
│   ├── python/                              # Python interpreter for the builds
│   ├── release-*-public/                    # ICON public releases
│   └── squashfs/                            # ICON builds packed as squashfs images
├── input/                                   # All input data
│   ├── cesm2icon/                           # CESM data for generating ICON boundary conditions
│   ├── icon/                                # ICON-specific input
│   │   ├── common/                          # Grid-independent input
│   │   │   ├── aerosol_volcanic_cmip6/      # Volcanic aerosols
│   │   │   ├── greenhouse_gases/            # Greenhouse gas scenarios, Cariolle ozone
│   │   │   ├── MACv2_simple_plumes_merged/  # Anthropogenic aerosol plumes
│   │   │   ├── radiation/                   # RRTMGP gas optics
│   │   │   └── solar_radiation/             # Solar irradiance
│   │   ├── global/                          # ICON global model input
│   │   │   └── grids/
│   │   │       ├── atmo/
│   │   │       │   ├── R02B05_0019/         # One folder per atmosphere grid
│   │   │       │   │   ├── icon_grid_0019_R02B05_G.nc
│   │   │       │   │   ├── aerosol_kinne/       # Aerosol climatologies
│   │   │       │   │   │   └── r0001/           # One subfolder per data revision
│   │   │       │   │   ├── external_parameter/  # Surface and land-sea mask data
│   │   │       │   │   ├── initial_conditions/  # Initial state of the atmosphere
│   │   │       │   │   ├── ozone/               # Ozone datasets
│   │   │       │   │   ├── ozone_old/           # Legacy ozone datasets
│   │   │       │   │   └── sst_and_seaice/      # SST and sea-ice boundary conditions
│   │   │       │   ├── 0033-0016/           # Atmosphere grid 0033 with ocean land-sea mask 0016
│   │   │       │   │   ├── hd/              # Hydrological discharge
│   │   │       │   │   │   └── r0002/
│   │   │       │   │   └── land/            # JSBACH land surface
│   │   │       │   │       └── rcscs/
│   │   │       │   ├── .../
│   │   │       │   └── index.txt            # Mapping RnBk grids to official grid ID
│   │   │       └── ocean/
│   │   │           ├── R02B10_0059/         # One folder per ocean grid
│   │   │           │   ├── icon_grid_0059_R02B10_O.nc
│   │   │           │   └── ocean/
│   │   │           │       ├── initial_conditions/  # Initial state of the ocean
│   │   │           │       └── restart/             # Ocean restarts used as initial state
│   │   │           └── .../
│   │   ├── public/                          # Public data
│   │   │   └── grids/                       # Public grids from the ICON Grid Server
│   │   │       ├── dwd/                     # DWD grids
│   │   │       └── mpim/                    # MPI-M grids
│   │   └── rcm/                             # ICON-CLM regional input
│   │       ├── independent/                 # Input independent of the domain
│   │       ├── europe011/                   # EURO-CORDEX 0.11° domain
│   │       └── .../
│   ├── misc/                                # Non-ICON input
│   │   └── OMIP/                            # Ocean Model Intercomparison Project forcing
│   └── muphys/                              # Input and reference output for muphys
├── output/                                  # Shared model output
├── pool/
│   └── data/                                # Data pool of the ICON buildbot CI
├── reference/                                # Reference datasets
│   ├── observations/                         # Ground-based or in-situ observations
│   │   └── eObs/                             # E-OBS daily gridded meteorological data for Europe
│   │       ├── eObs28.0/
│   │       ├── eObs29.0/
│   │       ├── eObs30.0/
│   │       └── eObs31.0/
│   ├── reanalysis/                           # Reanalysis datasets (e.g. ERA5)
│   │   ├── ERA5/                             # ERA5 data retrieved from CDS
│   │   └── dkrz/                             # Synced from DKRZ, ready-to-use for SPICE (CLM runs)
│   │       ├── ERA5/                         # ERA5 (updated as soon as new data is available)
│   │       └── ERAInterim/                   # ERAInterim (static)
│   ├── satellite/                            # Satellite observations for validation
│   └── model_comparisons/                    # Reference data from other models
└── uenvs/                                    # Software stack images (see README.md)
```

### Adding Data

The pool is shared by all users of `cws01`. To keep it usable for everyone, please follow
these rules when adding data:

- **One folder per grid.** Data on a single grid go into the folder of that grid,
  `atmo/RnnBkk_<grid ID>/` or `ocean/RnnBkk_<grid ID>/`. Data that depend on an atmosphere
  grid and an ocean land-sea mask, such as hydrological discharge and land surface data of
  coupled runs, go into `atmo/<atmosphere ID>-<ocean ID>/`.
- **One subfolder per revision.** Files copied from the DKRZ pool on Levante keep the
  revision of that pool (e.g. `r0100`). Data generated on Säntis go into `rcscs/`.
- **Document the data.** Add a `README` to each new folder with the source, the creation
  date, the scripts used and a contact person, as described in the
  [data handling recommendations](../best_practices/data_handling/recommendations.md).
- **Make your data readable for everyone.** New files and folders in `cws01` are not
  readable for other users by default. Other members must also be able to add data next
  to yours, but must not be able to change your files. After adding data, run the
  following for the folder you added (`X` keeps executables runnable, symbolic links are
  skipped):

    ```shell
    find <folder> -user "$USER" ! -type l -exec chmod o+rX {} +
    find <folder> -user "$USER" -type d -exec chmod g+w {} +
    ```

- **Stripe large files.** Files of several GB are read faster when they are spread over
  multiple storage targets. Set a progressive layout on a new folder before copying data
  into it:

    ```shell
    lfs setstripe -E 4M -c 1 -S 1M -E 64M -c 4 -S 1M -E -1 -c 32 -S 4M <folder>
    ```

    The layout of a folder applies only to files created in it afterwards. Files moved
    into it with `mv` keep their old layout. To restripe existing files in place (path,
    owner and permissions stay the same), run the following on a transfer node (`xfer`
    partition). It needs write access to the file and free quota of the file's size while
    it runs:

    ```shell
    lfs migrate -E 4M -c 1 -S 1M -E 64M -c 4 -S 1M -E -1 -c 32 -S 4M <file>
    ```

- **Do not modify or delete other people's files.** Contact the owner or the maintainer
  listed above instead.

## Input data pools

=== "Santis"
    ```shell
    /capstor/store/cscs/userlab/cws01/input/icon
    ```  
=== "Balfrin"
    ```shell
    /scratch/mch/jenkins/icon/pool/data/ICON
    ```
=== "Euler"
    ```shell
    /cluster/work/climate/icon_input
    ```

## Testing input data pool

The input data for standard ICON tests are stored in a [Git-lfs repository :material-open-in-new:](https://gitlab.dkrz.de/icon/testing-input-data){:target="_blank"}.

=== "Santis"
    ```shell
     /capstor/store/cscs/userlab/cws01/ci/testing-input-data
    ```  
=== "Balfrin"
    ```shell
    /scratch/mch/icontest/testing-input-data
    ```
=== "Euler"
    ```shell
    /cluster/work/climate/icon_testing_input
    ```
