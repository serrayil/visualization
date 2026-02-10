# Visualization 2: Annual Electricity Use vs Gross Floor Area (2024)

The data was accessed at: https://open.toronto.ca/dataset/annual-energy-consumption/ 

The visualization uses data from the file: 02_activities/assignments/annual-energy-consumption-data-2024.xlsx

## Software
This visualization (02_activities/assignments/python_scatterplot.png) was created using Python (02_activities/assignments/python_scatter_plot_code.ipynb), via libraries pandas and matplotlib.

## Intended Audience
The intended audience includes municipal energy managers, sustainability analysts and a general academic audience interested in understanding patterns of electricity consumption across public properties.

## Message
This scatter plot illustrates the relationship between Gross Floor Area (square feet) and annual electricity consumption (kWh) for properties in Toronto. While larger buildings generally consume more electricity, the visualization reveals substantial variability among buildings of similar size. This suggests that operational characteristics and building function play a significant role in electricity demand beyond physical size alone.

The following filters were applied:
`Meter Type = Electric – Grid`
`Start Date year = 2024`

Monthly meter readings were aggregated to calculate annual electricity use per property.

## Design
Several design considerations guided the construction of this visualization:
- A scatter plot was chosen to reveal both overall trends and variability between buildings.
- Transparency (alpha = 0.35) was applied to points to reduce overplotting and highlight dense regions.
- Axis labels, units and a title were included to support interpretability.
- Outliers were intentionally retained, as they represent energy intensive facilities that are important for analysis rather than errors to be removed.

## Reproducibility
This visualization is reproducible. All data cleaning, filtering, aggregation and plotting steps are documented in a Jupyter notebook. The aggregated dataset used to generate the plot was exported as: annual_electricity_totals_for_plot.csv

This allows the visualization to be regenerated or reused in other tools.

## Accessibility
The visualization avoids reliance on color alone by using a single color with transparency. Font sizes, axis labels, and titles are clearly legible. The accompanying text description provides context for readers using assistive technologies.

## Impacted Communities
Decisions informed by this visualization could affect building occupants and local communities if used to prioritize energy retrofits or operational changes.

## Feature Selection
The analysis focuses on:
- Gross Floor Area
- Annual electricity consumption (kWh)

Other meter types (e.g., natural gas or steam) were excluded to ensure unit consistency and avoid misleading comparisons.

## Underwater Labour
Significant preparatory work included converting date fields, filtering meter types, aggregating monthly readings into annual totals, handling missing or invalid floor area values and validating that extreme values represented real facilities rather than data errors.





