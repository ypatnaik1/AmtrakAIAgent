# Using AI to Explore New Amtrak Corridors

**Yogi Patnaik** · AI for Urban Sustainability · December 2026

This project explores how a local large language model and geospatial analysis can help identify and explain possible intermediate stops for new Amtrak corridors. I compared three routes to see how population, existing station access, and stop order affect the resulting maps.

## Results

| Corridor | Map | Main finding |
| --- | --- | --- |
| Phoenix to Las Vegas | [View map](outputs/Amtrak_Route_Phoenix_AZ_to_Las_Vegas_NV.png) | The five-stop itinerary included Kingman and Needles, but the sequence doubled back toward Lake Havasu City after Kingman. |
| Detroit to Atlanta | [View map](outputs/Amtrak_Route_Detroit_MI_to_Atlanta_GA.png) | The itinerary connected Toledo, Columbus, Cincinnati, and Knoxville. Maysville added a visible detour between Cincinnati and Lexington. |
| Philadelphia to Irvine | [View map](outputs/Amtrak_Route_Philadelphia_PA_to_Irvine_CA.png) | The cross-country itinerary stayed close to the reference corridor and included Indianapolis, Kansas City, and Flagstaff. |

## Methodology

The [analysis notebook](amtrak_v22.ipynb) draws a straight reference line between each pair of endpoints and uses a buffer to identify nearby cities and Amtrak stations. The same workflow runs for all three corridors. Endpoint distance determines the buffer, population threshold, spacing, and target number of intermediate stops.

Python selects the mapped stops using population, existing station access, proximity to mapped passenger rail track, and position along the corridor. It also checks whether swapping adjacent stops improves the itinerary. A local Llama 3.1 model, run through Ollama and connected to geospatial tools through LangChain, summarizes the evidence and discusses candidate stops.

The blue lines connect city points with straight segments. These conceptual maps support early screening. Evaluating an operating route would require connected track geometry, service rights, travel times, and ridership estimates.

## Data

Place these inputs in `data/` using the filenames below. Keep the companion files for each shapefile in the same folder.

| Filename | Source |
| --- | --- |
| `census_places.txt` | U.S. Census Bureau, 2025 Gazetteer Files, national places file |
| `city_population.csv` | U.S. Census Bureau, Vintage 2025 subcounty population estimates |
| `amtrak_stations.geojson` | National Transportation Atlas Database, Amtrak Stations |
| `cb_2025_us_state_5m.shp` | U.S. Census Bureau, 2025 Cartographic Boundary Files |
| `North_American_Rail_Network_Lines.shp` | National Transportation Atlas Database, North American Rail Network Lines, Passenger Rail View |

## Run locally

1. Install [Ollama](https://ollama.com/) and make sure it is running. Download the model:

   ```bash
   ollama pull llama3.1:8b
   ```

2. In your Python environment, install the notebook dependencies:

   ```bash
   python -m pip install jupyterlab pandas geopandas shapely matplotlib langchain langchain-ollama
   ```

3. From the repository root, launch JupyterLab:

   ```bash
   jupyter lab
   ```

4. Open `amtrak_v22.ipynb` and run the cells from top to bottom. The checked-in maps under `outputs/` show the results discussed above.

## Next steps

Measure how many extra miles each stop adds between its neighbors, compare alternative stop orders, and evaluate the strongest itineraries on a connected rail network.
