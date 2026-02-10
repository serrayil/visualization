# Visualization 1: Histogram of Annual Electricity Use (2024)

The data was accessed at: https://open.toronto.ca/dataset/annual-energy-consumption/ 

The visualization uses data from the file: 02_activities/assignments/annual-energy-consumption-data-2024.xlsx. This visualization (02_activities/assignments/excel_histogram.png) shows the distribution of annual electricity consumption per property in the City of Toronto.

## Software
This visualization was created using excel.

## Intended Audience
The intended audience includes municipal energy managers, sustainability analysts and a general academic audience interested in understanding patterns of electricity consumption across public properties.

## Message
The histogram shows that annual electricity consumption is highly right skewed. Most properties consume relatively small amounts of electricity, while a small number of energy intensive facilities account for very large usage values.

## Design
Several design choices were made to improve interpretability:
- A bin width of 250,000 kWh was selected to provide meaningful resolution among lower-consumption properties.
- An overflow bin at 5,000,000 kWh was used to prevent extreme values from dominating the visualization.
- Clear axis labels and a descriptive title were added to support accessibility and comprehension.

## Reproducibility
The underlying data were aggregated to sum annual electricity use per property for 2024. The aggregated dataset was used as the input for the Excel visualization. 

## Accessibility
The visualization uses a simple bar chart with high contrast and does not rely on color alone to convey meaning. Axis abels and titles are descriptive to support readers.

## Impacted Communities
Decisions informed by this visualization could affect building occupants and local communities if used to prioritize energy retrofits or operational changes.

## Feature Selection
Only electricity meters (Electric–Grid) were included to ensure unit consistency. Other energy sources were excluded to avoid misleading comparisons.

## Underwater Labour
Significant preparatory work included cleaning meter data, filtering by year and meter type, aggregating monthly readings into annual totals, selecting appropriate bin widths and identifying outliers.
