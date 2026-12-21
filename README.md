# README


**Title**: E{Z}-kriging: Exploring the World of Ordinary Kriging

**Author**: Dennis Walvoort <dennis.walvoort@wur.nl>

**Affiliation**: Wageningen University & Research, The Netherlands

**Version**: 0.2

**Description**: E{Z}-kriging is educational software that makes it easier for students without a mathematical background to explore the world of kriging. It is interactive, self-explanatory, and easy to use (hence the name, to be pronounced as 'Easy-kriging'). Last but not least: it is available for free. By dragging points and sliding sliders, students will learn features like:

  - the distance effect (a.k.a. Tobler's First Law of Geography);
  - the screening effect illustrating that kriging is a non-convex interpolator;
  - the declustering effect;
  - the effect of aggregation (a.k.a. 'upscaling');
  - the effect of the variogram model and its parameters (nugget, sill and range);
  - the effect of scaling the variogram;
  - the effect of data values and configuration;
  - how kriging can be turned into a nearest neighbour interpolator or a local mean interpolator.

**Keywords**: ordinary kriging; point kriging; block kriging; geostatistics; variogram; teaching

**Programming language**: Borland Delphi 7

**System requirements**: E{Z}-kriging was originally written for MS-Windows. However, it can also be run on Unix-like operating systems like Linux and macOS using [Wine](https://en.wikipedia.org/wiki/Wine_(software)).

**File description**:

  - E{Z}-kriging.exe: the MS-Windows executable;
  - E{Z}-kriging.pdf: the user manual, which can be viewed in presentation mode.
  - README.md: this file
  - ezkriging2.html: a modern, self-contained browser edition (no installation or network access required).

## Modern web edition — E{Z} Kriging II

`ezkriging2.html` is a single-file, dependency-free modern adaptation of E{Z}-kriging. Open it directly in any modern browser. It starts with an empty map and always estimates at the **centre of the map**:

  - left-click the map to add a sample, drag an existing sample to move it, right-click a sample to remove it, and edit the values in the table;
  - all sample markers share a single colour per theme, and the hover tooltip reports the sample's Euclidean distance to the estimate point;
  - four colour themes — Gruvbox, Nord, Catppuccin and Dracula — selectable from the top bar, with a background-free ring-and-text logo;
  - ordinary and simple kriging, for point or rectangular block support;
  - block support shows the block outline and its discretization points on the map, with independent X/Y block-size sliders (defaulting to half the variogram range) and an adjustable N×N block discretization; the X/Y sizes can be linked or unlocked;
  - **all samples are retained** in the kriging system — there is no search radius or neighbour limit;
  - a model-only variogram (no experimental variogram or auto-fit) controlled by draggable handles for nugget, sill, and major/minor range (range handles sit on the curve shoulders), with an Isotropic/Anisotropic mode and a dashed data-variance reference line;
  - the variogram sill is a fixed model parameter; newly added samples get random Z values centered on 50 with expected variance near the default sill (100);
  - geometric **anisotropy** with a rotatable angle dial; the map shows the resulting range ellipse;
  - spherical, exponential, Gaussian and linear variogram models;
  - simple kriging automatically uses the sample mean;
  - kriging weights, including the weight assigned to the mean in simple kriging (`1 − Σw`), the Lagrange parameter, and the advanced diagnostic variables;
  - a clear LHS/RHS presentation of the kriging system and sample CSV export.

Model settings, theme and any current samples are saved locally in the browser. Use **Reset** to return to the empty initial state.

This web edition is **Roberto Rolo**'s version of the original E{Z}-Kriging by **Dennis Walvoort**.

**History**: The first version of E{Z}-kriging was developed in 2001 for the geostatistics course at Wageningen University. Since 2004, it used to be published on the former AI_GEOSTATS website, currently archived [here](https://web.archive.org/web/20241013080528/https:/wiki.52north.org/AI_GEOSTATS/SWEZKriging). Since 2026, it has a [DOI](https://doi.org/10.4121/8f7c64de-8fed-4d27-ba91-f0cc1509529d).

**Reviews**:

- [perrygeo](https://www.perrygeo.com/so-you-want-to-learn-to-learn-about-kriging.html)

**Licence**: [MIT](https://opensource.org/license/mit)
