# Velkscala

<div align = "center">
<img src = "https://cdn.confoederatio.org/logos/crd_coat_of_arms_logo.png" height = "64">
<br><br>
  <img src = "https://cdn.confoederatio.org/velkscala/83.velkscala.jpg" width = "100%">
<br><br>
<div align = "center">
  Figure 1. Estimated aggregate populations for males aged 15-30yo in 1400AD, with corresponding population pyramids.
</div>
<br>

[![Join our community (Element Matrix)!](https://img.shields.io/badge/chat-on%20matrix-51bb9c?style=for-the-badge)](https://matrix.to/#/#confoederatio:matrix.confoederatio.org) [![Join our community!](https://img.shields.io/discord/548994743925997570?label=Discord&style=for-the-badge)](https://discord.gg/89kQY2KFQz) ![](https://img.shields.io/github/languages/code-size/ConfoederatioVF/Velkscala?style=for-the-badge)

</div>

## Abstract.

> [!NOTE]
> **Velkscala** is part of the **Naissance World Model**, a digital model of human society from 10000BC to Now.
> - E-mail: [vf@confoederatio.org](mailto:vf@confoederatio.org)
> - Collation: [Github](https://github.com/ConfoederatioVF/Collation) | [Projects](https://projects.confoederatio.org/c/Collation)
> - Dataview: https://dataview.confoederatio.org/
> - <ins>Download:</ins>
>   - Stadestér (Cities, part of Velkscala) | [Github](https://github.com/ConfoederatioVF/Stadester) | [Projects (1.1)](https://projects.confoederatio.org/c/Stadester) | [Datavault](https://datavault.confoederatio.org/s/QcXSrmcA7qYSmR6)
>   - **Velkscala (Demographics)** | [Github](https://github.com/ConfoederatioVF/Velkscala) | [Datavault (1.0)](https://datavault.confoederatio.org/s/44Pfgt7ya8wE77b)
>     - Hollinger (Ecology) | [GitHub](https://github.com/ConfoederatioVF/Hollinger) | [Datavault (1.0)](https://datavault.confoederatio.org/s/L6qFywbosK3Fy5E)
>   - Eoscala (Economics) | [Github](https://github.com/ConfoederatioVF/Eoscala) | [Datavault (1.5)](https://datavault.confoederatio.org/s/2Kytdej7ABpw4rr)
>   - Atlas (Polities) | [Github](https://github.com/ConfoederatioVF/Atlas) | [Datavault (0.7)](https://datavault.confoederatio.org/s/rPntqXwCxzXg4Bk)

**Velkscala** is a geospatial database of demographic and land use indicators from 10000BC-2025AD, at 5-arcmin resolution. Most rasters are WGS84 Equirectangular, 4320×2160, and split into 127 timesteps: 1000-year intervals from 10000BC to 1AD, 100-year intervals from 1AD-1700AD, at 10-year intervals from 1700AD to 1950AD, and at 1-year intervals from 1950AD-2025AD.


`population_density`, `population_rural`, `population_total`, `population_urban` are major indicators, and as such, have been modelled at 100-year intervals between 10000BC to 1AD, using radiocarbon-watershed binning and disaggregation methodologies. 

Using an anchoring methodology with cropland, pasture, and urban population, each watershed’s cumulative population was then backcalculated using summed probability distributions. All watersheds are anchored to 1AD due to [ArchaeoGLOBE](https://doi.org/10.1126/science.aax1192) constraints.

[**Stadestér**](https://github.com/ConfoederatioVF/Stadester/), which includes individual city and settlement databases is included separately. Since rasters are encoded as GeoPNG, `app.R` contains an R Shiny app able to decode GeoPNGs. [**Hollinger**](https://github.com/ConfoederatioVF/Hollinger/) is also included in this dataset release, and contains non-ALCC and land use estimates. Generally, natural changes in geomorphology or biome are labelled in the `landcover` directory.

---

This is the testing and validation repository for **Velkscala**, a geospatial database on population and demographics from 10000BC to 2025AD. Figures and methods reports are prepared here, sorted by version. For the actual data pipelines involved in generating Velkscala data, please check [Collation](https://github.com/ConfoederatioVF/Collation).

## File Structure.

<details open>
<summary><h3>Velkscala Metadata.</h3></summary>

**Cities.**

- `capital_cities/` - Contains all capital city information as well as the state IDs they are part of. State IDs are defined by Atlas (Polities), specifically the Detailed branch.
  - `capital_cities/chunk_<#>.txt` - Contains a given state ID range alongside their capital city history. States with no fixed capitals are marked ‘ACAPITAL’, and have a corresponding `.reason` field as to why this is.
- `city_metadata.json` - Contains city metadata for the present version, including historical city names and capital city status (along with the state IDs they are the capital of). Optional.
- `stadester_1.1_base.json` - Base cities without satellite merging. Contains only city populations and names.
- `stadester_1.1_extended.json` - Hybrid cities, merged with satellite data. Contains city populations, names, area, extents, density, rate of natural increase, and modelled density at city centre.

**Demographics.**

- `age_sex/` - Age/sex cohort structures, aggregates.
  - The following age cohorts are available: 
    - `00`: 0-1 year olds.
    - `01`: 1-5 year olds.
    - `05` - `75`: 5-year age bands from 5 years of age to 75 years of age.
    - `80+`: Those aged 80 and older.
  - `f/m_<age>_<year>.png` - Contains total populations stratified by age and sex.
- `births/` - Total aggregate births.
- `deaths/` - Total aggregate deaths, stratified by sex.
  - `female_deaths_<year>.png` - Total female deaths modelled for this year.
  - `male_deaths_<year>.png` - Total male deaths modelled for this year.
- `migration/` - Net migration flows, stratified by sex.
  - `female_net_migration_<year>.png` - Total female net migration.
  - `male_net_migration_<year>.png` - Total male net migration.
  - `net_migration_<year>.png` - Lump-sum net migration, both sexes.
- `population_density/` - Population density by ihb/km².
- `population_rural/` - Total rural and periurban populations.
- `population_total/` - Total aggregate populations.
- `population_urban/` - Total urban populations.

**Land Use.**
 
<div align = "center">
  <img src = "https://cdn.confoederatio.org/velkscala/17.velkscala.png" width = 50%"><br><br>
  Figure 2. Land-use reconstructions for Velkscala vs. LUH2.
</div>
<br>

- `landcover/` - Separate land cover models, part of [Hollinger](https://github.com/ConfoederatioVF/Hollinger). All landcover rasters are assessed at 5-arcmin. Vector data is also available for discrete classifications.
  - `anthromes.nc`: Replacement Anthromes12k classifications.
    - 0: Water
    - 11: Urban; 12: Mixed settlements
    - 21: Rice villages; 22: Irrigated villages, 23: Rainfed villages, 24: Pastoral villages
    - 31: Residential irrigated croplands, 32: Residential rainfed croplands, 33: Populated croplands, 34: Remote croplands
    - 41: Residential rangelands, 42: Populated rangelands, 43: Remote rangelands
    - 51: Residential woodlands, 52: Populated woodlands, 53: Remote woodlands, 54: Inhabited drylands
    - 61: Wild woodlands, 62: Wild drylands, 63: Ice
  - `holdridge_lifezones.nc`: Holdridge lifezones (Biomes).
    - 0: Water
    - 1: Polar desert
    - 2: Subpolar dry tundra, 3: Subpolar moist tundra, 4: Subpolar wet tundra, 5: Subpolar rain tundra
    - 6: Boreal desert, 7: Boreal dry scrub, 8: Boreal moist forest, 9: Boreal wet forest, 10: Boreal rain forest
    - 11: Cool temperate desert, 12: Cool temperate desert scrub, 13: Cool temperate steppe, 14: Cool temperate moist forest, 15: Cool temperate wet forest, 16: Cool temperate rain forest
    - 17: Warm temperate desert, 18: Warm temperate desert scrub, 19: Warm temperate thorn steppe, 20: Warm temperate dry forest, 21: Warm temperate moist forest, 22: Warm temperate wet forest, 23: Warm temperate rain forest
    - 24: Subtropical desert, 25: Subtropical desert scrub, 26: Subtropical thorn woodland, 27: Subtropical dry forest, 28: Subtropical moist forest, 29: Subtropical wet forest, 30: Subtropical rain forest
    - 31: Tropical desert, 32: Tropical desert scrub, 33: Tropical thorn woodland, 34: Tropical very dry forest, 35: Tropical dry forest, 36: Tropical moist forest, 37: Tropical wet forest, 38: Tropical rain forest
  - `koeppen_geiger.nc`: Köppen-Geiger (Climate).
    - 0: Water
    - 1: Af (Tropical, rainforest), 2: Am (Tropical, monsoon), 3: Aw (Tropical, savannah)
    - 4: BWh (Arid, desert, hot), 5: BWk (Arid, desert, cold), 6: BSh (Arid, steppe, hot), 7: BSk (Arid, steppe, cold)
    - 8: Csa (Temperate, dry summer, hot summer), 9: Csb (Temperate, dry summer, warm summer), 10: Csc (Temperate, dry summer, cold summer)
    - 11: Cwa (Temperate, dry winter, hot summer), 12: Cwb (Temperate, dry winter, warm summer), 13: Cwc (Temperate, dry winter, cold summer)
    - 14: Cfa (Temperate, no dry season, hot summer), 15: Cfb (Temperate, no dry season, warm summer), 16: Cfc (Temperate, no dry season, cold summer)
    - 17: Dsa (Cold, dry summer, hot summer), 18: Dsb (Cold, dry summer, warm summer), 19: Dsc (Cold, dry summer, cold summer), 20: Dsd (Cold, dry summer, very cold winter)
    - 21: Dwa (Cold, dry winter, hot summer), 22: Dwb (Cold, dry winter, warm summer), 23: Dwc (Cold, dry winter, cold summer), 24: Dwd (Cold, dry winter, very cold winter)
    - 25: Dfa (Cold, no dry season, hot summer), 26: Dfb (Cold, no dry season, warm summer), 27: Dfc (Cold, no dry season, cold summer), 28: Dfd (Cold, no dry season, very cold winter)
    - 29: ET (Polar, tundra), 30: EF (Polar, frost)
  - `landarea.nc`: Land/Glacier/Sea surface area (km²). Land is positive, glaciers are negative (abs. value), and sea is 0.
  - `trewartha.nc`: Trewartha (Climate).
    - 0: Water
    - 1: Ar (Tropical wet), 2: Am (Tropical monsoon), 3: Aw (Tropical wet-dry, dry winter), 4: As (Tropical wet-dry, dry summer)
    - 5: BWh (Subtropical/tropical desert), 6: BWk (Temperate/boreal desert), 7: BSh (Subtropical/tropical steppe), 8: BSk (Temperate/boreal steppe)
    - 9: Cs (Subtropical dry summer), 10: Cw (Subtropical dry winter), 11: Cr (Subtropical humid)
    - 12: Do (Temperate oceanic), 13: Dc (Temperate continental)
    - 14: Eo (Boreal oceanic), 15: Ec (Boreal continental)
    - 16: Ft (Polar tundra), 17: Fi (Polar ice cap)
  - `carrying_capacity/k_eff_<year>.png` - Estimated carrying capacity per gridcell, based on a coupled Miami-Montréal model with additive terms: [Ramankutty et al. (2002)](https://doi.org/10.1046/j.1466-822x.2002.00294.x) for agricultural capacity, [Binford (2001)](https://archive.org/details/constructingfram0000binf)-[Eriksson et al. (2012)](https://www.pnas.org/doi/10.1073/pnas.1209494109) for aquatic capacity, and [Tallavaara et al. 2018](https://www.pnas.org/doi/pdf/10.1073/pnas.1715638115) for hunter-gatherers.
  - `elevation/elevation_<year>.png` - Elevation in metres from contemporaneous sea level.
  - `evapotranspiration/`: 
    - The following time periods are available:
      - `01-12`: Months from January to December (mm/month).
      - `annual`: Combined values for the selected timestep (mm/year).
    - `aet/evapotranspiration_aet_<time>_<year>.png`:  Actual evapotranspiration.
    - `pet/evapotranspiration_pet_<time>_<year>.png`: Potential evapotranspiration
  - `landarea/land_surface_<year>.geojson.gz` - Vector files for changing coastlines and lakes, with a spatial precision of ±1km (30-arcsec).
  - `metadata/global_island_arrival_year.png` - Human settlement years and voyaging windows for islands and isolated landmasses (float32).
  - `precipitation/` - Rainfall for the selected time interval.
    - The following time periods are available:
      - `01-12`: Months from January to December (mm/month).
      - `annual`: Combined values for the selected timestep (mm/year).
    - `precipitation_<time>_<year>.png`
  - `temperature/` - Mean temperature in centigrade for the selected time interval.
    - The following time periods are available:
      - `01-12`: Months from January to December (average C for that month).
      - `annual`: Combined values for the selected timestep (average C for that year).
    - `temperature_<time>_<year>.png`
  - `water_availability/w_eff_<year>.png` - Infiltrated annual precipitation, multi-flow-direction routed river runoff, alluvial/valley groundwater, shallow/artesian watertables and oases, and irrigation form effective precipitation.   
      
    The effective mm/yr rate is used to calculate effective AET/PET, bounding gridcell values from 0-1. Palaeoriver considerations, including estuaries and watersheds are taken into consideration.

- `landuse/` - Landuse covariates, largely processed from Hollinger, with legacy compatibility for the [History Database of the Global Environment (HYDE)](https://hyde-portal.geo.uu.nl/).   
    
  HYDE suffixes are given as `<year>AD/BC.png`. [Hollinger](https://github.com/ConfoederatioVF/Hollinger/) differs in modelling changes in coastline as well as marginal coasts and island nations.
  - `alcc/` - Anthropogenic Land Cover Change, modelled from [KK10](https://journals.sagepub.com/doi/10.1177/0959683610386983) and [LUH2](https://luh.umd.edu/). Due to its input datasets, it is the only indicator to not model coastline changes.
  - `conv_rangeland`: Converted Rangeland (km^2/cell)
  - `cropland`: Cropland (km^2/cell)
  - `grazing`: Grazing Land (km^2/cell)
  - `ir_norice`: Irrigated Non-Rice Cropland (km^2/cell)
  - `ir_rice`: Irrigated Rice Cropland (km^2/cell)
  - `pasture`: Pasture Area (km^2/cell)
  - `rangeland`: Rangeland Area (km^2/cell)
  - `rf_norice`: Rainfed Non-Rice Cropland (km^2/cell)
  - `rf_rice`: Rice Cropland (km^2/cell)
  - `shifting`: Shifting Cultivation (km^2/cell)
  - `tot_irri`: Irrigated Area (km^2/cell)
  - `tot_rainfed`: Rainfed Non-Rice Cropland (km^2/cell)
  - `tot_rice`: Rice Cropland (km^2/cell) 
  - These population artefacts are for internal/developer use only in **Partial Substrata Modelling**. Please use top-level variables under **Demographics** for actual population work.
  - `popc_`: Total Population (pop/cell)
  - `popd_`: Population Density (pop/km^2)
  - `rurc_`: Rural Population (pop/cell)
  - `uopp_`: Built-Up Area (km^2/cell)
  - `urbc_`: Urban Population (pop/cell)
 
</details>
<details>
  <summary><h2>Methodology.</h2></summary>
  <details open>
<summary><h3>Age/Sex (Total)</h3></summary>

Aggregate populations per age/sex cohort. Age bands are 0-1, 1-5, 5-year age bands until 80+, and 80+ respectively, isomorphic to WorldPop. Sexes as calculated are male/female. You can view the individual population pyramid of a country by clicking on it.

#### Methodology

Multinomial logit regression across covariates as specified below; logits for age/sex bands are normalised to 0-1 and then multiplied across **Population (Total)**. This was broadly modelled after the methodology that [WorldPop used](https://www.worldpop.org/current-projects/completed-projects/mapping-population-age-and-sex-structures-at-high-resolution/). 
- Source code: [Github](https://github.com/ConfoederatioVF/Collation/tree/main/histmap/3.data_transform/age_sex) | [Projects](https://projects.confoederatio.org/Confoederatio/Collation/src/branch/main/histmap/3.data_transform/age_sex)

Normalisation periods are separated out into three phases:

1. Prior to 1750, decreasing PAVA/isotonic regression is used at the global and ISO3 levels, ensuring monotonicity.
2. Between 1750-1850, a logistic kernel regime (transition between PAVA and Whittaker-Henderson) is applied with a steepness of `8` [1].
3. After 1850, we use coupled Whittaker-Henderson graduations with Huber loss.
- Mathematical description: [Velkscala Modelling Report, 8 October 2026](https://confoederatio.org/papers/Velkscala%20Modelling%20Report%20-%208%20October%202026.pdf)
  - This includes descriptions of parameters used.

__Sources:__
These list sources for direct training data only.
1. [WorldPop (2019)](https://hub.worldpop.org/geodata/summary?id=24798), methodology described by [Pezzulo et al. (2017)](https://dx.doi.org/10.1038/sdata.2017.89)
2. [UN World Population Prospects (2024)](https://population.un.org/wpp/). Backcalculated/projected forwards using WorldPop/Velkscala distributions. See **Population (Total)** for more information on Velkscala.
3. [Human Mortality Database](https://www.mortality.org/). Used for countries prior to 1950AD.

__Covariates:__
Covariates are used for both consistent training and hindcasting.
- [Hollinger](https://github.com/ConfoederatioVF/Hollinger/): `conv_rangeland`, `cropland`, `grazing`, `ir_norice`, `ir_rice`, `pasture`, `rangeland`, `rf_norice`, `rf_rice`, `shifting`, `tot_irri`, `tot_rainfed`, `tot_rice`, `uopp_`
- [Velkscala 1.0](https://datavault.confoederatio.org/s/44Pfgt7ya8wE77b): `popc_`, `popd_`, `rurc_`, `urbc_`
- [Eoscala 1.5](https://datavault.confoederatio.org/s/2Kytdej7ABpw4rr): `discretionary_income`, `disposable_income`, `gdp_nominal`, `gdp_pc`, `gdp_ppp`, `gdp_ppp_pc`, `gini`, `net_income`, `net_wealth`
- Delta covariates (annualised changes in Eoscala/Velkscala rasters).

**Confused about how covariates were calculated?** Click the corresponding mapmode to highlight their methodology.

__Footnotes:__
1. This is because 1750-1850 has 8 time-steps in between at decadal resolution. It begins at 1750, since this is the first year with an HMD entry.

</details>

<details open>
<summary><h3>Births (Total)</h3></summary>

Aggregate annualised births per gridcell.

#### Methodology

Calculated as a residual of the demographic balancing equation after reconciliation for net migration and infant mortality, the former of which is estimated first. Births weighted least squares model (share of 0-1yo age band attributable to births rather than migration).
**Note.** Deaths are hindcasted in the same logical turn and reconciled to fulfil the demographic balancing equation.
- Mathematical description: [Velkscala Modelling Report, 8 October 2026](https://confoederatio.org/papers/Velkscala%20Modelling%20Report%20-%208%20October%202026.pdf)
- Source code: [Github](https://github.com/ConfoederatioVF/Collation/tree/main/histmap/2.data_cleaning/births_deaths_OLS) | [Projects](https://projects.confoederatio.org/Confoederatio/Collation/src/histmap/2.data_cleaning/births_deaths_OLS)

__Sources:__
These list sources for direct training data only.
1. [Niva et al. (2023)](https://doi.org/10.1038/s41562-023-01689-4)
2. [UN World Population Prospects (2024)](https://population.un.org/wpp/). Backcalculated/projected forwards using Niva et al./Velkscala distributions. See **Population (Total)** for more information on Velkscala.
3. [Human Mortality Database](https://www.mortality.org/). Used for countries prior to 1950AD.

__Covariates:__
Covariates are used for both consistent training and hindcasting.
- [Hollinger](https://github.com/ConfoederatioVF/Hollinger/): `conv_rangeland`, `cropland`, `grazing`, `ir_norice`, `ir_rice`, `pasture`, `rangeland`, `rf_norice`, `rf_rice`, `shifting`, `tot_irri`, `tot_rainfed`, `tot_rice`, `uopp_`
- [Velkscala 1.0](https://datavault.confoederatio.org/s/44Pfgt7ya8wE77b): `popc_`, `popd_`, `rurc_`, `urbc_`
- [Eoscala 1.5](https://datavault.confoederatio.org/s/2Kytdej7ABpw4rr): `discretionary_income`, `disposable_income`, `gdp_nominal`, `gdp_pc`, `gdp_ppp`, `gdp_ppp_pc`, `gini`, `net_income`, `net_wealth`
- Delta covariates (annualised changes in Eoscala/Velkscala rasters).

**Confused about how covariates were calculated?** Click the corresponding mapmode to highlight their methodology.

</details>

<details open>
<summary><h3>Deaths (Total)</h3></summary>

Aggregate annualised deaths per gridcell.

#### Methodology

Calculated as a residual of the demographic balancing equation after reconciliation for net migration and births, the former of which is estimated first. Deaths weighted least squares model (share of cohort declines attributable to births rather than migration), after Euler-Lotka normalisation, i.e. for changes in births affecting decline of subsequent cohorts.
**Note.** Births are hindcasted in the same logical turn and reconciled to fulfil the demographic balancing equation.
- Mathematical description: [Velkscala Modelling Report, 8 October 2026](https://confoederatio.org/papers/Velkscala%20Modelling%20Report%20-%208%20October%202026.pdf)
- Source code: [Github](https://github.com/ConfoederatioVF/Collation/tree/main/histmap/2.data_cleaning/births_deaths_OLS) | [Projects](https://projects.confoederatio.org/Confoederatio/Collation/src/histmap/2.data_cleaning/births_deaths_OLS)

__Sources:__
These list sources for direct training data only.
1. [Niva et al. (2023)](https://doi.org/10.1038/s41562-023-01689-4)
2. [UN World Population Prospects (2024)](https://population.un.org/wpp/). Backcalculated/projected forwards using Niva et al./Velkscala distributions. See **Population (Total)** for more information on Velkscala.
3. [Human Mortality Database](https://www.mortality.org/). Used for countries prior to 1950AD.

__Covariates:__
Covariates are used for both consistent training and hindcasting.
- [Hollinger](https://github.com/ConfoederatioVF/Hollinger/): `conv_rangeland`, `cropland`, `grazing`, `ir_norice`, `ir_rice`, `pasture`, `rangeland`, `rf_norice`, `rf_rice`, `shifting`, `tot_irri`, `tot_rainfed`, `tot_rice`, `uopp_`
- [Velkscala 1.0](https://datavault.confoederatio.org/s/44Pfgt7ya8wE77b): `popc_`, `popd_`, `rurc_`, `urbc_`
- [Eoscala 1.5](https://datavault.confoederatio.org/s/2Kytdej7ABpw4rr): `discretionary_income`, `disposable_income`, `gdp_nominal`, `gdp_pc`, `gdp_ppp`, `gdp_ppp_pc`, `gini`, `net_income`, `net_wealth`
- Delta covariates (annualised changes in Eoscala/Velkscala rasters).

**Confused about how covariates were calculated?** Click the corresponding mapmode to highlight their methodology.

</details>

<details open>
<summary><h3>Migration (Gender) (Total)</h3></summary>

Aggregate annualised net migration, stratified by sex per gridcell. See **Net Migration** for more information on the methodology used.

</details>

<details open>
<summary><h3>Net Migration (Total)</h3></summary>

Aggregate annualised net migration of both sexes per gridcell.

#### Methodology

Raw aggregates estimated by weighted least squares (WLS) over covariates, with Tukey's fences/log-tail normalisation used to preserve spatial variance.
- Mathematical description: [Velkscala Modelling Report, 8 October 2026](https://confoederatio.org/papers/Velkscala%20Modelling%20Report%20-%208%20October%202026.pdf)
- Source code: [Github](https://github.com/ConfoederatioVF/Collation/tree/main/histmap/2.data_cleaning/migration_OLS) | [Projects](https://projects.confoederatio.org/Confoederatio/Collation/src/histmap/2.data_cleaning/migration_OLS)

(1,2) are sources for direct training data only; (3) was the model specification used during clamping.
1. [Niva et al. (2023)](https://doi.org/10.1038/s41562-023-01689-4)
2. [UN World Population Prospects (2024)](https://population.un.org/wpp/). Backcalculated/projected forwards using Niva et al./Velkscala distributions. See **Age/Sex**, **Population (Total)** for more information on Velkscala.
3. [Rogers and Castro (1981)](https://pure.iiasa.ac.at/id/eprint/1543/1/RR-81-030.pdf) via [Husinger (2022)](https://raw.githubusercontent.com/AppliedDemogToolbox/Hunsinger_MMSRCode/master/MMSRCode.R)

__Covariates:__
Covariates are used for both consistent training and hindcasting.
- [Hollinger](https://github.com/ConfoederatioVF/Hollinger/): `conv_rangeland`, `cropland`, `grazing`, `ir_norice`, `ir_rice`, `pasture`, `rangeland`, `rf_norice`, `rf_rice`, `shifting`, `tot_irri`, `tot_rainfed`, `tot_rice`, `uopp_`
- [Velkscala 1.0](https://datavault.confoederatio.org/s/44Pfgt7ya8wE77b): `popc_`, `popd_`, `rurc_`, `urbc_`
- [Eoscala 1.5](https://datavault.confoederatio.org/s/2Kytdej7ABpw4rr): `discretionary_income`, `disposable_income`, `gdp_nominal`, `gdp_pc`, `gdp_ppp`, `gdp_ppp_pc`, `gini`, `net_income`, `net_wealth`
- Delta covariates (annualised changes in Eoscala/Velkscala rasters).

**Confused about how covariates were calculated?** Click the corresponding mapmode to highlight their methodology.

</details>

<details open>
<summary><h3>Population Density (ihb/km^2)</h3></summary>

Population density per gridcell in terms of inhabitants per square kilometre, i.e. total population divided by land area.

</details>

<details open>
<summary><h3>Population (Total)</h3></summary>

Total inhabitants per gridcell, not adjusted for landarea. Fractional inhabitants represent a population density thinner than one per gridcell, i.e. for semi-sedentary or nomadic populations, or accounting for intra-year migration.

#### Methodology

- Source code: [Github](https://github.com/ConfoederatioVF/Collation/tree/main/histmap/2.data_cleaning/population_Velkscala) | [Projects](https://projects.confoederatio.org/Confoederatio/Collation/src/branch/main/histmap/2.data_cleaning/population_Velkscala)

Dasymetric allocation model based on a Viscount substrata with manual outlier masking (see the [Stadester](https://projects.confoederatio.org/c/Stadester), and [Viscount](https://github.com/CAD-Preserves/Operation-VISCOUNT/) repositories) for more information on specific outliers and clamps. Viscount differs from HYDE3.5 in being a systematic scrape of every publicly accessible local archaeological register, historical subadministrative enumeration, census, and settlement gazetteer (~100GB total in historical artefacts).

Archaeological layers were regression kriged over baseline carrying capacity rasters from [Hollinger](https://github.com/ConfoederatioVF/Hollinger). Settlements were overlaid on top of the raw substrata. Mass-conserving and temporally aware constraints were applied to the bottom-up reconciliation process (ADM3 > ADM2 > ADM1 > ADM0) to yield initial Velkscala rasters.

---

- Source code (Radiocarbon): [Github](https://github.com/ConfoederatioVF/Collation/tree/main/histmap/2.data_cleaning/population_c14bazAAR) | [Projects](https://projects.confoederatio.org/Confoederatio/Collation/src/branch/main/histmap/2.data_cleaning/population_c14bazAAR)

Before 1AD, we model population in 100-year increments using radiocarbon dates as a proxy for population density. Dates were taken from 28 databanks in [c14bazAAR](https://github.com/ropensci/c14bazAAR) and deduplicated. Dates were then binned to [WMO Watersheds](https://grdc.bafg.de/products/basin_layers/wmo_basins/), allowing for the estimation of prehistoric demography via summed probability distributions, see [Kelly et al. (2025)](https://doi.org/10.1073/pnas.2419454122) and [Price et al. (2021)](https://doi.org/10.1016/j.jas.2021.105473) for a discussion of the technique.

Calibration was done via IntCal20 and SHCal20, see [OxCal](https://c14.arch.ox.ac.uk/oxcalhelp/hlp_curves.html). 1AD is the recommended global cutoff by [ArchaeoGLOBE](https://www.science.org/doi/10.1126/science.aax1192). Individual corrections were issued for populations in Northern America, see [Tacitus and Kätzchen (2025)](https://doi.org/10.5281/zenodo.17180328).

Urban population was then overlaid on top of the substrata. Watersheds served as areal masks for underlying HYDE estimations of rural population.

</details>

<details open>
<summary><h3>Population (Rural) (Rural and periurban population, total)</h3></summary>

Defined as the residual of total population minus the urban population, i.e. both rural and periurban populations. See **Population (Total)** and **Population (Urban)** for more information on their respective methodologies.

</details>

<details open>
<summary><h3>Population (Urban) (Urban population, total)</h3></summary>

Defined as populations directly attached to an identifiable historical city, scanline allocation and buffering using ensemble regional modelling from [Angel (2010)](https://www.lincolninst.edu/app/uploads/legacy-files/pubfiles/1861_1171_angel_iii_final.pdf), [Clark (1951)](https://doi.org/10.2307/2981088) and [Stanilov and Sykora (2014)](https://doi.org/10.1002/9781118295861) via [Pénzes et al. (2023)](https://doi.org/10.3390/land12091682). Clark's law was used unconditionally prior to 1945AD.

See **Stadestér** for more information on the specific methodology used to assemble databanks of historical cities.

</details>

<details open>
<summary><h3>Anthropogenic Land Cover Change (ALCC) (km^2/cell)</h3></summary>

Anthropogenic land use area per gridcell (cropland, managed pasture, and built-up land) in km^2/cell, dervied from KK10 and LUH2.

#### Methodology

Globally scaled ALCC model from [Hurtt et al. (2020)](https://doi.org/10.5194/gmd-13-5425-2020) and [Kaplan and Krumhardt (2010)](https://doi.org/10.1594/PANGAEA.871369). Referred to internally as KK10LUH2.

The anthropogenic land use fraction per gridcell was then summed up for both models respectively, and the two were averaged over their common domain. Where the domain was not shared, it fell back to the most recent model with availability for the target year; LUH2 after 850AD, KK10 prior to 850AD.
- Source code: [Github](https://github.com/ConfoederatioVF/Collation/tree/main/histmap/2.data_cleaning/population_KK10LUH2) | [Projects](https://projects.confoederatio.org/Confoederatio/Collation/src/2.data_cleaning/population_KK10LUH2)

</details>

<details open>
<summary><h3>Converted Rangeland (km^2/cell)</h3></summary>

Defined as rangeland being placed on a potential forest area, and thus being converted; relevant to DVGM and climate models.

Taken directly from [Hollinger](https://github.com/ConfoederatioVF/Hollinger/).

</details>

<details open>
<summary><h3>Cropland (km^2/cell)</h3></summary>

Total cropland area, after 1960 identical to FAO's category 'Arable land and permanent crops'.

Taken directly from [Hollinger](https://github.com/ConfoederatioVF/Hollinger/).

</details>

<details open>
<summary><h3>Grazing (km^2/cell)</h3></summary>

Total land used for grazing, after 1960 identical to FAO's category 'Permanent meadows and pastures'.

Taken directly from [Hollinger](https://github.com/ConfoederatioVF/Hollinger/).

</details>

<details open>
<summary><h3>Irrigated Non-Rice Cropland (km^2/cell)</h3></summary>

All crops cultivated under irrigation, with the exception of rice.

Taken directly from [Hollinger](https://github.com/ConfoederatioVF/Hollinger/).

</details>

<details open>
<summary><h3>Irrigated Rice Cropland (km^2/cell)</h3></summary>

All rice crops cultivated under irrigation.

Taken directly from [Hollinger](https://github.com/ConfoederatioVF/Hollinger/).

</details>

<details open>
<summary><h3>Pasture (km^2/cell)</h3></summary>

Defined as grazing land with an aridity index >0,5; assumed to be more intensively managed. (Converted in climate models).

Taken directly from [Hollinger](https://github.com/ConfoederatioVF/Hollinger/).

</details>

<details open>
<summary><h3>Rangeland (km^2/cell)</h3></summary>

Defined as grazing land with an aridity index <0,5; assumed to be less or not managed. (Not converted in climate models).

Taken directly from [Hollinger](https://github.com/ConfoederatioVF/Hollinger/).

</details>

<details open>
<summary><h3>Rainfed Non-Rice Cropland (km^2/cell)</h3></summary>

Cropland reliant upon being rainfed (rather than irrigated), excluding rice cultivation.

Taken directly from [Hollinger](https://github.com/ConfoederatioVF/Hollinger/).

</details>

<details open>
<summary><h3>Rainfed Rice Cropland (km^2/cell)</h3></summary>

Rice cropland reliant upon being rainfed (rather than irrigated).

Taken directly from [Hollinger](https://github.com/ConfoederatioVF/Hollinger/).

</details>

<details open>
<summary><h3>Shifting Cultivation (km^2/cell)</h3></summary>

Unlike other HYDE variables, this was assessed in 1deg cells. Described as temporary agriculture in which cultivation occurs for a short period and is then fallowed post-exhaustion.

Taken directly from [Hollinger](https://github.com/ConfoederatioVF/Hollinger/).

</details>

<details open>
<summary><h3>Total Irrigated Area (km^2/cell)</h3></summary>

Total actual irrigated area, including both rice and non-rice areas.

Taken directly from [Hollinger](https://github.com/ConfoederatioVF/Hollinger/).

</details>

<details open>
<summary><h3>Total Rainfed Area (km^2/cell)</h3></summary>

Total area reliant upon being rainfed, not including rice areas.

Taken directly from [Hollinger](https://github.com/ConfoederatioVF/Hollinger/).

</details>

<details open>
<summary><h3>Total Rice Cultivation (km^2/cell)</h3></summary>

Total rice cultivation including both rainfed and irrigated varieties.

Taken directly from [Hollinger](https://github.com/ConfoederatioVF/Hollinger/).

</details>
</details>
