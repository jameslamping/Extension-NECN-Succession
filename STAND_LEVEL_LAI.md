# NECN v8.3.1 with stand-level site LAI

This branch (`stand-level-lai`) is NECN Succession v8.3.1 (LANDIS-II-Foundation master, commit `8ed5e10`) with two changes to how site leaf area index (LAI) is computed. It is meant for use until the change is merged into the Foundation's master branch.

A compiled DLL is attached to the [stand-level LAI release](../../releases) of this repository.

## Why

In NECN 8.3.1 and earlier, site LAI is the sum of each cohort's own saturating curve, `MaximumLAI × woodC / (KLAI + woodC)`. Every cohort starts its own curve from zero, so splitting the same stand into more cohorts raises site LAI without limit. With 10-year cohorts a stand can reach a site LAI of 50 or more, far above what forests carry. Site LAI drives establishment (the LightLAI curves) and competition, so this changes which species regenerate.

## What changed

1. **Stand-level site LAI** (`CohortBiomass.SiteLAIContribution`). Each cohort adds its share of one stand-level curve:

   `MaximumLAI × woodC_cohort / (KLAI + woodC_site)`

   The site LAI no longer depends on how the stand is split into cohorts. A cohort's own curve still sets its own growth limit (`GrowthLAI`), as before. There is no `MinLAI` floor on the site contribution.

2. **Competition from the whole stand's LAI** (`Main.ComputeSiteTreeLAI`, `SiteVars.SiteTreeLAI`). Site tree LAI is computed once per month, before cohorts grow, and every cohort's competition limit uses it. Before, competition read a running sum, so cohorts processed early saw less LAI than those processed late.

Files changed: `src/CohortBiomass.cs`, `src/Main.cs`, `src/SiteVars.cs`. Inputs and outputs are unchanged.

## Tests

- **Cohort split:** the same stand entered as 1, 5 or 25 cohorts (lodgepole pine 150 Mg/ha, Douglas-fir 300 Mg/ha, mixed 300 Mg/ha) gives the same site LAI, matching the formula to within 0.03. The unpatched code gives 5.7 to 62 for the lodgepole stand.
- **Landscape (North Cascades, 30 years):** site LAI stays within the range of FIA plots of the same stand biomass. The unpatched code climbs past 20.
- This build was run in the `climatelibrary:v6` Docker image (LANDIS-II Core v8, Climate Library v6), and gives byte-identical output to the build used for the tests above.

## You must reparameterize

The same species parameters do not mean the same thing under this change.

- **`MaximumLAI` and `KLAI`** are now stand-level parameters: the LAI of a stand of that species against the stand's wood carbon. Refit them, for example from FIA plots with the [NECN Parameter Builder](https://github.com/jameslamping/NECN_Parameter_Builder) ("stand-level" mode).
- **`LightLAIShape`, `LightLAIScale`, `LightLAILocation`, `LightLAIAdjust`** were fitted against the old, inflated site LAI. Refit them on the stand-level scale (Parameter Builder step 5).
- **`MaximumANPP`**: new `MaximumLAI`/`KLAI` values change how fast small cohorts grow, because a cohort's own LAI sets its growth limit. Retune `MaximumANPP` with single-cell runs against observed growth.
- **`CompetitionIndex`**: recheck it, since the site LAI it multiplies is now much lower on most landscapes.
- Do **not** use an LAI rescale meant for the unpatched code.

## Install

The DLL keeps the name and version of NECN 8.3.1 (`Landis.Extension.Succession.NECN-v8.dll`), so it replaces the installed one:

- **Windows:** back up and replace `C:\Program Files\LANDIS-II-v8\extensions\Landis.Extension.Succession.NECN-v8.dll`.
- **Docker / Linux:** mount it over the image's copy, for example
  `-v /path/Landis.Extension.Succession.NECN-v8.dll:/opt/landis-ii/Core-Model-v8-LINUX/build/Release/Landis.Extension.Succession.NECN-v8.dll:ro`

## Build

The LANDIS-II library DLLs are not in the repository. Put these in `src/lib/` (from [Support-Library-Dlls-v8](https://github.com/LANDIS-II-Foundation/Support-Library-Dlls-v8) or an existing LANDIS-II v8 install): `Landis.Library.Climate-v6`, `Landis.Library.InitialCommunity.Universal-v2`, `Landis.Library.Metadata-v2`, `Landis.Library.Parameters-v2`, `Landis.Library.Succession-v10`, `Landis.Library.UniversalCohorts-v2`. Then:

```bash
cd src
dotnet build -c Release
```

The DLL is written to `src/bin/Release/netstandard2.0/`.
