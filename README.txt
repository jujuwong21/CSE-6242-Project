========================================================================================================
========================================================================================================


Noisy Data, Noisier Neighbors: Decoding Urban Noise in NYC’s 311 Data


6242 Group Project - Team 173
Matt Benjamin, Christopher Cameron, Yude Chen, Juliette Wong

========================================================================================================
========================================================================================================

The NYC 311 Noise Complaint analysis (2014-2024) consists of baseline 311 noise complaint model with street construction permits and events data, 
transforming them into monthly metrics by community district for predictive modeling. This CODE folder consists of several jupyternotebook files 
along with four folders as shown below:



CODE folder
|
+-- D3-lib: D3.js libraries used for the visualization in index.html 
|   
+-- JS: containing multiple JavaScript files to support the visualization in index.html
|
+-- data: folder containing csv and other data files (not exhaustive)
|   |
|   +--	Construction_Permit_to_CD_Counts_Example.xlsx
|   |	An example to show how does street construction permit explode to construction counts per community board
|   |
|   +-- NYC_DCP_GeoJSON.geojson
|   |	Geojson from NYC Department of City Planning to delineate the community boards used   
|   |
|   +-- NYC_community_districts.json
|   |   GeoJSON file that has the community district boundaries for NYC, used to create the Choropleth map. 
|   |
|   +-- complaint_count_historical.csv
|   |   CSV containing aggregated complaint counts from 2014-2024. This was created by aggregating the 311 noise complaint dataset from 
|   |   NYC Open Data (filtered to 2014-2024) by month and complaint type. This is read into the web application and is used in the "Historical Data" tab.
|   |   
|   +-- forecasts_combined.csv: 
|   |   CSV containing forecasted complaint counts for 2025 for our different models. This is read into the web application and 
|   |   is used in the "Predictive Models" tab.
|   |   
|   +-- lookup_boroCD_community_board.csv
|   |   CSV containing the mapping between BoroCD (unique identifier) and community district name. It also includes a description column containing 
|   |   key neighborhoods and landmarks in each community district. This is used to "join" our complaint count data with other datasets that use BoroCD
|   |   
|   +-- methods.txt
|   |   txt file providing an overview of our predictive models that is added to the top of the "Predictive Models" tab
|   |   
|   +-- overview.txt
|   |   txt file providing an overview of our project that is added to the top of the "Historical Data" tab
|
+-- Utils: python scripts used to support the analysis
|   |
|   +-- CD_conversion.py
|   |	This python script is used in `NYC_Construction_Permit.ipynb` to provide geospatial utilities for assigning NYC Borough Community District (BoroCD) 
|   |	codes to construction permits and other geographic records. It uses shapely and geopandas for geometric operations. 
|   |	Required python packages are listed in `NYC_Construction_Permit.ipynb` and no direct execution on this script is needed. 
|   |
|   +-- Construction_to_311_Noise.py
|   |	This python script is used in `NYC_Construction_Permit.ipynb` to transforms NYC street construction permit records into monthly time-series 
|   |	metrics aggregated by community district for noise complaint modeling. Required python packages are listed in `NYC_Construction_Permit.ipynb` 
|   |	and no direct execution on this script is needed. 
|   |
|   +-- helpers.py
|   |	This python script is used in `NYC_Construction_Permit.ipynb` to provides utility functions for downloading, cleaning, 
|   |	and visualizing NYC street construction permit data. Required python packages are listed in `NYC_Construction_Permit.ipynb` 
|   |	and no direct execution on this script is needed. 
|
+-- NYC311_EDA.ipynb
|	[DESCRIPTION]
|	This Jupyter notebook performs an exploratory data analysis (EDA) of NYC Open Data's 311 Service Requests dataset, 
|	specifically focusing on noise complaints from January 1, 2014 to December 31, 2024. The data snapshot was obtained on October 22, 2025.
|	[INSTALLATION]
|	Standard python libraries that can be installed using `pip` or `Conda`, include
|		- requests
|		- matplotlib
|		- numpy
|		- pandas
|		- textwrap
|		- squarify 
|		- json
|  		- tlviz
|	[EXECUTION]
|	Ensure 311_Service_Requests_Combined.csv is in the same directory as the notebook, and execute cells sequentially from top to bottom.
|	If this is the first time for you to execute the codes, you will need to call API and download the 311 data as described in section 1.
|
+--NYC_Construction_Permit.ipynb
|	[DESCRIPTION]
|	This Jupyter notebook analyzes NYC street construction permit data from 2014-2024, focusing on assigning community district information 
|	and transforming permit records into monthly metrics for noise complaint modeling.
|	[INSTALLATION]
|	Standard python libraries that can be installed using `pip` or `Conda`, include
|		- requests
|		- matplotlib
|		- numpy
|		- pandas
|		- textwrap
|		- squarify 
|		- json
|		- geopandas
|		- shapely 
|		- os
|		- warnings
|	[EXECUTION]
|	Ensure below data is available to execute cells sequentially from top to bottom.
|	If this is the first time for you to execute, the codes will download and process the csv files as needed
|		- `data/WIP_street_construction_permits.csv`
|		- `data/WIP_street_construction_permits_with_cd.csv`
|		- `data/monthly_active_work_counts.csv`
|		- `data/monthly_average_linearfeet.csv`
|
+-- month_complainttype_location_tensor_decomp.ipynb
|	[DESCRIPTION]
|	This Jupyter notebook analyzes NYC permitted event data from 2014-2024, processing temporal patterns to 
|	support noise complaint modeling through time-series decomposition and forecasting.
|	[INSTALLATION]
|	- Data acquisition: event_permit_full_date_only.csv
|		1. Visit: https://data.cityofnewyork.us/City-Government/NYC-Permitted-Event-Information-Historical/bkfu-528j/explore
|		2. Apply filter: 'Start Date/Time' BETWEEN '2014-01-01 12:00:00 AM' AND '2024-12-31 11:59:59 PM'
|		3. Download as CSV
|   4. Create 'Year_Month' column based on Year and Month from 'start_date_time' column
|		5. Save to `data/event_permit_full_date_only.csv`
|
|	- Standard python libraries that can be installed using `pip` or `Conda`, include
|		- pandas 
|		- numpy 
|		- scikit-learn 
|		- tensorly 
|		- matplotlib 
|		- statsmodels 
|		- darts
|	[EXECUTION]
|	Ensure event_permit_full_date_only.csv is in the data/directory. Open notebook in Jupyter/IDE and run all cells sequentially.
|	Optional: Uncomment save blocks (marked with comments) to export processed data as CSV files for archival/reuse.
|	Output files (if save blocks uncommented):
|		- Processed event data with temporal features
|		- Monthly aggregated event counts by location
|		- Forecast results and model predictions
|
+-- index.html 
|	[DESCRIPTION]
|	This is the underlying HTML file used for our web application, a dashboard-style application that visualizes both predictive and historical 311 noise
|	complaint counts.
|	[INSTALLATION]
|	None needed! The underlying datasets, D3.js libraries, and all other code used for the visualizations are stored locally.
|	[EXECUTION]
|	To run the application locally, save the project to a single directory. In your terminal, navigate to that directory. Then, to start a local web server, run 
|	the command 'python -m http.server 8000'. Finally, open your web browser and go to http://localhost:8000/ to access the application. One can alternatively 
|	view the web application without running the app locally by going to https://github.gatech.edu/pages/jwong88/cse6242-team173-project/ (Note: A Georgia Tech 
|	GitHub account is required to view this link.)
|
+-- style.css: contains CSS styling for the index.html web application
|
+-- README.txt
