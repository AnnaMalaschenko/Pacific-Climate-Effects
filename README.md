## Project Summary
This project analyzes datasets to get insights into climate change in the Pacific territories.

## Repository Structure
```
Pacific-Climate-Effects/
├── data/
│   ├── clean_water.csv                  # Use of safely managed drinking water services
│   ├── rainfall_anomalies.csv           # Precipitation anomalies
│   └── sea_level_anomalies.csv          # Sea level anomalies
├── notebooks/
│   ├── eda_rainfall.ipynb               # Rainfall exploratory analysis
│   ├── eda_sea_level_anomalies.ipynb    # Sea level exploratory analysis
│   └── eda_water_services.ipynb         # Drinking water services exploratory analysis
├── pacific sea level rise.pdf           # Findings slides
└── README.md
```

## Findings
Across 21 Pacific territories, median sea level change went from being around 0 before the year 2007, up to a 10 centimeters per year increase in water levels after that, and aside from a few years, sea level rise was consistently present. This was especially true between 2017-2023, showing 7 years of a consistent 10 centimeter rise in yearly water levels across most of the areas.

Over the span of 31 years, all pacific regions experienced a net increase in sea level rise. The highest overall sea level rise since 1992 was observed for Niue, Solomon Islands, and Tonga at 1.7 meters (5'7") over 31 years, about the height of an adult person, and ~1.5x higher than the least impacted territories at 1.1 meters (3'7"), about the height of a 6 year old child.

What this means is that in a span of 3 decades, buildings become uninhabitable due to the encroaching water line and flood risks, and kids lose their childhood home.

Regarding drinking water access, there are a few factors at play here: 
1) Territories are seeing rising sea levels, endangering their drinking water sources.
2) Safely managed drinking water source usage indicates people have access to them. 
3) Some of these territories have shown increases in accessing safe water, some have shown decreases.
	
Papua New Guinea, Kiribati and Samoa saw an ~11-16% increase in the proportion of their population using drinking water services from 2001-2020. The reason is unclear.

On the other hand, Solomon Islands and French Polynesia saw some of the biggest decreases in usage, a 11.44% and 8.51% change respectively. This is especially worrying for the Solomon Islands, who have had the highest sighted sea level rise of 5 feet and 7 inches over 31 years.

The question then is, where are Solomon Islands residents getting accessible, uncontaminated drinking water?

## Next Research Steps
What do the Solomon Islands and French Poly territories do to get most of their drinking water, and just how much of an impact do rising sea levels have on those water sources for two territories which are the most vulnerable? Are there any articles out there  that already cover their struggle with contamination? 

Solomon Islands had one of the biggest net increases in sea level rise over the years, at 1.7 meters (French Polynesia at 1.1). Along with potential drinking water contamination, sea water's encroachment on the coastline, leading to settlement disruption and forced movement, adds more to this story, which can serve as an example of climate change impacts on the Pacific.


## Currently Used Dataset Descriptions

1) Sea Level Anomalies: the difference between observed sea surface height and the 1993-2012 long-term reference baseline. Rising sea levels lead to contamination of water sources and coastline erosion.
2) Clean Water and Sanitation: Proportion of population using safely managed drinking water services. An improved drinking water source which is accessible on premises, available when needed and free from faecal and priority chemical contamination. ‘Improved’ drinking water sources include: piped supplies, boreholes and tubewells, protected dug wells, protected springs, rainwater, water kiosks, and packaged and delivered water. An increase in using this service means more people are accessing clean, safe water, while also putting strain on existing service capacity. A decrease in observed values would indicate less of the population is using the services, and is at risk of getting water from contaminated sources.
3) Precipitation anomalies: monthly precipitation values are summed to obtain annual totals per country.


## Data Source

The data that was used is found in the data folder in this repository, in the form of csv files. It can also be downloaded from the following links:

1) Sea Level Anomalies: https://stats.pacificdata.org/vis?lc=en&df[ds]=SPC2&df[id]=DF_CLIMATE_CHANGE&df[ag]=SPC&df[vs]=1.0&av=true&dq=A.SEA_LVL.&pd=,&to[TIME_PERIOD]=false
2) Clean Water and Sanitation: https://stats.pacificdata.org/vis?lc=en&df[ds]=ds%3ASPC2&df[id]=DF_SDG_06&df[ag]=SPC&df[vs]=3.0&dq=A.SH_H2O_SAFE...._T.....&pd=,&to[TIME_PERIOD]=false 
3) Precipitation anomalies: https://stats.pacificdata.org/vis?lc=en&df[ds]=SPC2&df[id]=DF_CLIMATE_CHANGE&df[ag]=SPC&df[vs]=1.0&av=true&dq=A.RAIN_ANOM.&pd=,&to[TIME_PERIOD]=false 
