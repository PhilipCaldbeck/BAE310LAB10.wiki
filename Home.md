# Laboratory 10: Python and AI

By: Philip Caldbeck

23 April 2025

# Summary:

Lab 10 for BAE 305 guides students through using Python, Pandas, and AI tools to analyze water quality data from the USGS. The lab is divided into three parts. In the first part, students work with a station database to extract unique site names and map their locations. The second part focuses on filtering and plotting test results from a larger dataset, allowing for the visualization of one or two water quality characteristics over time. In the final part, students build and deploy a Streamlit web app that lets users upload datasets, select contaminants, define value and date ranges, and view updated maps and trend plots. Throughout the lab, students are expected to use LLMs to help generate code and must document each AI prompt they use, along with the associated goal and model. Deliverables include a functioning app hosted on Streamlit, a GitHub repository containing the code, and a detailed lab report with prompt logs and app links.

# Materials:
* Computer with Internet Access

* Python IDE or Environment

* Python Libraries

* pandas

* matplotlib / seaborn / plotly

* streamlit

* geopandas / folium / pydeck (optional)

* Additional libraries as needed (e.g., numpy, datetime)

* Datasets (Downloaded from Canvas or USGS)

* station.csv – Contains water quality station information

* narrowresult.csv – Contains water quality test results

* GitHub Account


* Streamlit Community Cloud Account

* LLM AI Tool

* Web Browser

* Text Editor (if needed)

* Lab Report Template


# Assembly Procedure:

This procedure outlines the step-by-step setup and execution of Lab 10. Follow each step carefully to complete the lab, build your app, and prepare your final submission.

### 1. Prepare Your Environment

1.1. Ensure your computer has internet access.

1.2. Sign into your GitHub account (or create one if you don’t have it).

1.3. Sign up for Streamlit Community Cloud (https://streamlit.io/) using GitHub for easy integration.

1.4. Choose a Python environment:

Recommended: Google Colab, Anaconda, or GitHub Codespaces.

### 2. Obtain and Examine the Data

2.1. Download the following CSV files from Canvas:

station.csv

narrowresult.csv

2.2. Open both files using Excel, Google Sheets, or a text editor.

2.3. Review the column headers and note useful fields such as location, characteristic names, values, and timestamps.

### 3. Part 1 – Map Station Locations

3.1. Upload station.csv to your Python environment.

3.2. Use a Pandas script to:

Read the CSV file into a DataFrame.

Filter for unique station names and coordinates.

3.3. Use a mapping library (e.g., folium, pydeck, or plotly) to plot the stations on a map.

3.4. Ask your LLM (e.g., ChatGPT) to generate or help debug your code.

### 4. Part 2 – Plot Contaminant Trends

4.1. Upload narrowresult.csv to your environment.

4.2. Use Pandas to:

Read and clean the data (handle missing values, format dates).

Filter by a chosen contaminant (e.g., Nitrate, Phosphorus).

Group data by site and plot values over time using matplotlib, plotly, or seaborn.

4.3. Modify the code to allow two contaminants to be selected and plotted at once, with different Y-axes if necessary.

### 5. Part 3 – Build and Deploy the Streamlit App

5.1. On GitHub:

Create a new public repository named something like water-quality-app.

Add a blank file named streamlit_app.py. Commit it.

5.2. On Streamlit.io:

Click Create app, then select the GitHub repo you just made.

Choose main as the branch and streamlit_app.py as the main file path.

Set a custom App URL and click Deploy.

5.3. In Codespaces or your chosen editor:

Edit streamlit_app.py with the help of your LLM to:

Upload and load both CSV files.

Allow users to select a contaminant, date range, and value range.

Filter and map stations within those criteria.

Plot time-series trends for the selected contaminant(s).

5.4. Test the app using the Simple Browser window or directly from the Streamlit app URL.

5.5. Debug any issues and ask your LLM for help if needed.

### 6. Finalize and Submit

6.1. Add a requirements.txt file to your GitHub repo with all used libraries (e.g., streamlit, pandas, matplotlib, etc.).

6.2. Commit all changes with meaningful messages.

6.3. In your lab report, include:

All prompts used (with Goal, Model, and Prompt format).

GitHub repository URL.

Streamlit app URL.

6.4. Ensure your Streamlit app is live and publicly accessible.

# Test Procedures:

These test procedures will help ensure that each component of your lab—Python code, data visualizations, and the Streamlit app—is working correctly and meets all requirements.

### Test 1: Verify Data Import

Purpose: Confirm that both station.csv and narrowresult.csv can be successfully read into a Pandas DataFrame.

Steps:

Run the script that reads each CSV file using pd.read_csv().

Use df.head() and df.info() to inspect the first few rows and the structure.

Ensure there are no errors, and the data matches what is seen in Excel/Sheets.

Pass Criteria: Data loads with correct columns and no critical errors.

### Test 2: Unique Station Extraction
Purpose: Confirm that the function for extracting unique stations works as expected.

Steps:

Run the function to filter and display unique station names and coordinates.

Use df.drop_duplicates() or equivalent logic.

Check the output to ensure no station is repeated.

Pass Criteria: All station names and coordinates appear once and match the original dataset.

### Test 3: Mapping Station Locations
Purpose: Verify that the station map displays all locations correctly.

Steps:

Run your map generation code (e.g., using folium or pydeck).

Display the map in a Jupyter notebook, Colab, or as part of the Streamlit app.

Cross-check station locations with known coordinates (spot check 3–5 sites).

Pass Criteria: All stations are mapped and clickable (if interactive), with correct locations.

### Test 4: Plotting Single Characteristic
Purpose: Ensure the plot for a single contaminant shows trends by site.

Steps:

Filter for one contaminant (e.g., Nitrate).

Plot the values over time with each site shown as a separate line.

Check for a legend, labeled axes, and consistent time range.

Pass Criteria: Graph is legible, correct sites appear, and data trends make sense over time.

### Test 5: Dual-Characteristic Plot
Purpose: Test that the code correctly plots two selected characteristics at the same time.

Steps:

Select two characteristics (e.g., Nitrate and Phosphorus).

Ensure they appear as two separate Y-axes (if needed) with shared time on the X-axis.

Validate that both plots update dynamically and are distinguishable by color/label.

Pass Criteria: Both data series appear clearly, without overlap or confusion.

### Test 6: Streamlit App Upload
Purpose: Confirm that both CSV files can be uploaded in the Streamlit app.

Steps:

Open the deployed app using the Streamlit URL.

Use the file uploader widgets to load station.csv and narrowresult.csv.

Ensure files load without errors and data appears in tables or is used downstream.

Pass Criteria: App accepts both files and updates without crashing.

### Test 7: Filter by Contaminant and Date
Purpose: Verify that the app filters data based on selected contaminant, value range, and date range.

Steps:

Choose a contaminant and specify value/date ranges using sliders or input boxes.

Submit or apply the filter.

Check that only relevant data is displayed on the map and in plots.

Pass Criteria: Displayed results strictly match filter settings.

### Test 8: Map and Trend Update
Purpose: Confirm that the app dynamically updates both the map and the trend plot based on filters.

Steps:

Change the contaminant and range settings.

Verify that the map only shows sites within the filtered parameters.

Confirm the trend plot updates accordingly.

Pass Criteria: Both outputs reflect the filter changes in real time.

### Test 9: Deployment Verification
Purpose: Ensure the app is successfully deployed and accessible to others.

Steps:

Visit the public Streamlit app URL from a different browser or device.

Try uploading files, selecting filters, and viewing results.

Share the URL with a classmate or instructor to confirm access.

Pass Criteria: App loads and works on external devices without login or permission issues.

# Results:

# Part 1 -  Map It:

Below you will find the prompts used to generate the code for Part 1:

## Prompt 1

Goal: Access a CSV in JupyterLab, filter for unique water quality site names, and map their locations.

Model: ChatGPT (GPT-4)

Prompt: 

"I have a .csv file that i want to access in jupyterlab, a python IDE. Use your preferred LLM AI to generate a Python function that accesses the database, filters
for the names of water quality measurement sites, and displays the location information for
all sites without repetition.
3. Use your preferred LLM AI to create a map that pinpoints the location of every station in the
database.
can you write a code for this please, just leave the file name something universal that i can update in the code with my actual file name, which is station.csv"

## Prompt 2

Goal: Provide all CSV column headers from station.csv for reference in processing/filtering.

Model: ChatGPT (GPT-4)

Prompt: 

"the names of the headers in the csv file are the following:
OrganizationIdentifier OrganizationFormalName MonitoringLocationIdentifier MonitoringLocationName MonitoringLocationTypeName MonitoringLocationDescriptionText HUCEightDigitCode DrainageAreaMeasure/MeasureValue DrainageAreaMeasure/MeasureUnitCode ContributingDrainageAreaMeasure/MeasureValue ContributingDrainageAreaMeasure/MeasureUnitCode LatitudeMeasure LongitudeMeasure SourceMapScaleNumeric HorizontalAccuracyMeasure/MeasureValue HorizontalAccuracyMeasure/MeasureUnitCode HorizontalCollectionMethodName HorizontalCoordinateReferenceSystemDatumName VerticalMeasure/MeasureValue VerticalMeasure/MeasureUnitCode VerticalAccuracyMeasure/MeasureValue VerticalAccuracyMeasure/MeasureUnitCode VerticalCollectionMethodName VerticalCoordinateReferenceSystemDatumName CountryCode StateCode CountyCode AquiferName LocalAqfrName FormationTypeText AquiferTypeName ConstructionDateText WellDepthMeasure/MeasureValue WellDepthMeasure/MeasureUnitCode WellHoleDepthMeasure/MeasureValue WellHoleDepthMeasure/MeasureUnitCode ProviderName"

## Prompt 3

Goal: Analyze and visualize water quality data from a CSV by filtering on a characteristic and plotting each site over time.

Model: ChatGPT (GPT-4)

Prompt:

"Understand the results database downloaded from USGS.
a. Download the file named narrowresult.csv from the Canvas assignment.
b. Open the file using Excel or Google Sheets to examine its contents.
c. Take note of the headers and the types of information available in the database.
d. If you are using a cloud service, upload the file to your cloud environment.
2. Use your preferred LLM AI to generate a Python function that accesses the database, filters
for a desired water quality characteristic, and plots the results. Each site should be
represented as a separate line with a different color, where the Y-axis represents the
measured values and the X-axis represents time.
3. Ask the LLM AI to modify the code such that you can ask for two characteristics at the same
time."

## Prompt 4

Goal: Ask for help understanding why a graph isn't displaying in JupyterLab and how to view it.

Model: ChatGPT (GPT-4)

Prompt:

"it doesnt do anything, am i missing something? how do i see the graph in jupyter ide?"

## Prompt 5

Goal: Provide column headers for narrowresult.csv to help with filtering and plotting based on water quality characteristics.

Model: ChatGPT (GPT-4)

Prompt:

"here is the name of the headers:
OrganizationIdentifier OrganizationFormalName ActivityIdentifier ActivityStartDate ActivityStartTime/Time ActivityStartTime/TimeZoneCode MonitoringLocationIdentifier ResultIdentifier DataLoggerLine ResultDetectionConditionText MethodSpecificationName CharacteristicName ResultSampleFractionText ResultMeasureValue ResultMeasure/MeasureUnitCode MeasureQualifierCode ResultStatusIdentifier StatisticalBaseCode ResultValueTypeName ResultWeightBasisText ResultTimeBasisText ResultTemperatureBasisText ResultParticleSizeBasisText PrecisionValue DataQuality/BiasValue ConfidenceIntervalValue UpperConfidenceLimitValue LowerConfidenceLimitValue ResultCommentText USGSPCode ResultDepthHeightMeasure/MeasureValue ResultDepthHeightMeasure/MeasureUnitCode ResultDepthAltitudeReferencePointText ResultSamplingPointName BiologicalIntentName BiologicalIndividualIdentifier SubjectTaxonomicName UnidentifiedSpeciesIdentifier SampleTissueAnatomyName GroupSummaryCountWeight/MeasureValue GroupSummaryCountWeight/MeasureUnitCode CellFormName CellShapeName HabitName VoltismName TaxonomicPollutionTolerance TaxonomicPollutionToleranceScaleText TrophicLevelName FunctionalFeedingGroupName TaxonomicDetailsCitation/ResourceTitleName TaxonomicDetailsCitation/ResourceCreatorName TaxonomicDetailsCitation/ResourceSubjectText TaxonomicDetailsCitation/ResourcePublisherName TaxonomicDetailsCitation/ResourceDate TaxonomicDetailsCitation/ResourceIdentifier FrequencyClassInformationUrl ResultAnalyticalMethod/MethodIdentifier ResultAnalyticalMethod/MethodIdentifierContext ResultAnalyticalMethod/MethodName ResultAnalyticalMethod/MethodUrl ResultAnalyticalMethod/MethodQualifierTypeName MethodDescriptionText LaboratoryName AnalysisStartDate AnalysisStartTime/Time AnalysisStartTime/TimeZoneCode AnalysisEndDate AnalysisEndTime/Time AnalysisEndTime/TimeZoneCode ResultLaboratoryCommentCode ResultLaboratoryCommentText ResultDetectionQuantitationLimitUrl LaboratoryAccreditationIndicator LaboratoryAccreditationAuthorityName TaxonomistAccreditationIndicator TaxonomistAccreditationAuthorityName LabSamplePreparationUrl ProviderName"

Here is the final code that ChatGPT created as a result of the prompts provided to it:

## Final code for part 1:

```
import pandas as pd
import folium

def load_and_filter_sites(file_path):
    df = pd.read_csv(file_path, dtype=str)  # Read everything as string first

    # Convert lat/lon to numeric (may contain missing or invalid data)
    df['LatitudeMeasure'] = pd.to_numeric(df['LatitudeMeasure'], errors='coerce')
    df['LongitudeMeasure'] = pd.to_numeric(df['LongitudeMeasure'], errors='coerce')

    # Filter for water quality monitoring sites (optional: depends on your use case)
    # For now, we'll just remove duplicates by location name + lat/lon
    unique_sites = df.drop_duplicates(subset=['MonitoringLocationName', 'LatitudeMeasure', 'LongitudeMeasure'])

    # Drop rows with missing coordinates
    unique_sites = unique_sites.dropna(subset=['LatitudeMeasure', 'LongitudeMeasure'])

    return unique_sites

def plot_sites_on_map(sites_df):
    # Make sure the dataframe isn't empty
    if sites_df.empty:
        raise ValueError("No valid monitoring sites to plot.")

    # Center the map around the mean location
    m = folium.Map(
        location=[sites_df['LatitudeMeasure'].mean(), sites_df['LongitudeMeasure'].mean()],
        zoom_start=6
    )

    # Add markers for each site
    for _, row in sites_df.iterrows():
        folium.Marker(
            location=[row['LatitudeMeasure'], row['LongitudeMeasure']],
            popup=row['MonitoringLocationName']
        ).add_to(m)

    return m

# Example usage:
file_path = "station.csv"  # Update this to match your file name if needed
sites = load_and_filter_sites(file_path)
map_display = plot_sites_on_map(sites)
map_display
```



# Part 2 - What's Trending:

## Prompt 1:

Goal: Understand the results database downloaded from USGS and create a Python function to filter and plot the data for a specific water quality characteristic.

Model: ChatGPT

Prompt:

Understand the results database downloaded from USGS.
a. Download the file named narrowresult.csv from the Canvas assignment.
b. Open the file using Excel or Google Sheets to examine its contents.
c. Take note of the headers and the types of information available in the database.
d. If you are using a cloud service, upload the file to your cloud environment.
2. Use your preferred LLM AI to generate a Python function that accesses the database, filters for a desired water quality characteristic, and plots the results. Each site should be represented as a separate line with a different color, where the Y-axis represents the measured values and the X-axis represents time.

## Prompt 2:

Goal: Share the headers of the dataset for reference.

Model: ChatGPT

Prompt:

Here are the headers in my .csv:
OrganizationIdentifier	OrganizationFormalName	ActivityIdentifier	ActivityStartDate	ActivityStartTime/Time	ActivityStartTime/TimeZoneCode	MonitoringLocationIdentifier	ResultIdentifier	DataLoggerLine	ResultDetectionConditionText	MethodSpecificationName	CharacteristicName	ResultSampleFractionText	ResultMeasureValue	ResultMeasure/MeasureUnitCode	MeasureQualifierCode	ResultStatusIdentifier	StatisticalBaseCode	ResultValueTypeName	ResultWeightBasisText	ResultTimeBasisText	ResultTemperatureBasisText	ResultParticleSizeBasisText	PrecisionValue	DataQuality/BiasValue	ConfidenceIntervalValue	UpperConfidenceLimitValue	LowerConfidenceLimitValue	ResultCommentText	USGSPCode	ResultDepthHeightMeasure/MeasureValue	ResultDepthHeightMeasure/MeasureUnitCode	ResultDepthAltitudeReferencePointText	ResultSamplingPointName	BiologicalIntentName	BiologicalIndividualIdentifier	SubjectTaxonomicName	UnidentifiedSpeciesIdentifier	SampleTissueAnatomyName	GroupSummaryCountWeight/MeasureValue	GroupSummaryCountWeight/MeasureUnitCode	CellFormName	CellShapeName	HabitName	VoltismName	TaxonomicPollutionTolerance	TaxonomicPollutionToleranceScaleText	TrophicLevelName	FunctionalFeedingGroupName	TaxonomicDetailsCitation/ResourceTitleName	TaxonomicDetailsCitation/ResourceCreatorName	TaxonomicDetailsCitation/ResourceSubjectText	TaxonomicDetailsCitation/ResourcePublisherName	TaxonomicDetailsCitation/ResourceDate	TaxonomicDetailsCitation/ResourceIdentifier	FrequencyClassInformationUrl	ResultAnalyticalMethod/MethodIdentifier	ResultAnalyticalMethod/MethodIdentifierContext	ResultAnalyticalMethod/MethodName	ResultAnalyticalMethod/MethodUrl	ResultAnalyticalMethod/MethodQualifierTypeName	MethodDescriptionText	LaboratoryName	AnalysisStartDate	AnalysisStartTime/Time	AnalysisStartTime/TimeZoneCode	AnalysisEndDate	AnalysisEndTime/Time	AnalysisEndTime/TimeZoneCode	ResultLaboratoryCommentCode	ResultLaboratoryCommentText	ResultDetectionQuantitationLimitUrl	LaboratoryAccreditationIndicator	LaboratoryAccreditationAuthorityName	TaxonomistAccreditationIndicator	TaxonomistAccreditationAuthorityName	LabSamplePreparationUrl	ProviderName
my file name is narrowresult.csv

i am using Jupyter notebook a Python IDE.

## Prompt 3:

Goal: Ask for a modification of the Python function to handle two characteristics at the same time.

Model: ChatGPT

Prompt:

Ask the LLM AI to modify the code such that you can ask for two characteristics at the same time.

## Prompt 4:

Goal: Modify the code to allow for dynamic characteristic input and repeated graph generation without rewriting the code.

Model: ChatGPT

Prompt:

I want to adjust the code so that I can input the characteristic I'm interested in, plot it on a graph, and have the ability to input new characteristics without rewriting the code each time.

## Prompt 5:

Goal: Request a loop that will continuously prompt for a characteristic, plot the graph, and allow for new input.

Model: ChatGPT

Prompt:

How can I set up a loop that allows me to input one characteristic at a time, have it plot the graph, and then prompt me to input another characteristic or stop the loop?

## Prompt 6:

Goal: Modify the code so that two characteristics can be plotted on separate axes.

Model: ChatGPT

Prompt:

I want the code to allow me to input a second characteristic and plot both on separate axes. The graph should display the two characteristics on the Y-axis, one on the left and one on the right.

## Prompt 7:

Goal: Adjust the scaling for each characteristic on the graph’s y-axis to ensure proper visualization.

Model: ChatGPT

Prompt:

Can you modify the plot such that the y-axis values for each characteristic are scaled properly, ensuring that they don’t overlap? For instance, if one characteristic has values ranging from 0 to 1000, and another from 0 to 10, it should be visually comparable.

## Prompt 8:

Goal: Implement dynamic step size adjustment for different characteristics (like pH) for better scaling.

Model: ChatGPT

Prompt:

When inputting characteristics like pH or nitrate, I need to adjust the axis scaling based on the variable being plotted. Can you implement a dynamic approach to set the step size for the y-axis?

## Prompt 9:

Goal: Resolve errors related to adjusting the step size while ensuring proper scaling for different variables.

Model: ChatGPT

Prompt:

I am getting errors when trying to adjust the step size for pH and other characteristics. How can I fix this error while keeping the axis scaling appropriate for different values?

## Prompt 10:

Goal: Improve plotting to separate different monitoring sites in the graph with proper scaling and adjustable step size.

Model: ChatGPT

Prompt:

I am working with a CSV file with water quality data. When plotting, I want the graph to display each site's data separately in different colors. Also, how can I dynamically adjust the step size based on the characteristic's range?

## Prompt 11:

Goal: Ensure that the y-axis ticks are adjusted dynamically based on input values.

Model: ChatGPT

Prompt:

I want the graph to display a range of values that can be adjusted based on the characteristic entered, and ensure that the ticks on the y-axis are appropriate for each plot.

## Prompt 12:

Goal: Plot two water quality characteristics with proper scaling on separate axes.

Model: ChatGPT

Prompt:

I want the y-axis to display both characteristics on the left and right sides, respectively. Can you help me plot the data for two different water quality variables and scale them separately so that the data doesn’t overlap?

## Prompt 13:

Goal: Allow input for multiple characteristics to be plotted on separate y-axes with correct scaling.

Model: ChatGPT

Prompt:

How do I modify the code so that two different water quality characteristics can be plotted on separate y-axes, and the user is prompted to enter values and input new variables for plotting?

## Prompt 14:

Goal: Modify the Python function to plot input characteristics on separate y-axes without overlap.

Model: ChatGPT

Prompt:

Can you modify the Python function such that it prompts for the characteristics to be compared and plots them on the left and right sides of the graph without overlapping their scales?

## Prompt 15:

Goal: Allow for plotting multiple characteristics on separate axes with independent scaling.

Model: ChatGPT

Prompt:

How can I allow the user to input multiple characteristics to plot them on separate y-axes, with each characteristic being plotted on its own scale on either the left or right axis?

## Prompt 16:

Goal: Ensure proper scaling when comparing two characteristics with vastly different value ranges on separate axes.

Model: ChatGPT

Prompt:

I want the graph to scale each characteristic based on its range. So when comparing, for example, arsenic and aluminum, the graph should show their values properly scaled and displayed on separate axes.

## Prompt 17:

Goal: Ensure dynamic scaling of the y-axes based on the characteristics being compared.

Model: ChatGPT

Prompt:

How can I ensure the y-axes are dynamically scaled based on the characteristics that are input? For example, arsenic and aluminum should be plotted on separate axes, with their values scaled so they’re visually interpretable on the graph.

## Prompt 18:

Goal: Dynamically scale the y-axes for multiple water quality characteristics, keeping them visually interpretable.

Model: ChatGPT

Prompt:

Can I modify the plotting function to use dynamically adjusted y-axes when comparing different water quality characteristics, where the range for each axis is chosen based on the characteristic's values?

## Prompt 19:

Goal: Ensure that the y-axes for two characteristics with different value ranges are scaled properly.

Model: ChatGPT

Prompt:

I want to compare two characteristics with very different value ranges. How can I ensure that the y-axes for these characteristics are dynamically scaled so that their values are both represented accurately?

## Prompt 20:

Goal: Implement a plot with dynamic y-axis scaling for comparing two characteristics, each on its own axis.

Model: ChatGPT

Prompt:

I want to prompt the user for one or two characteristics and have the graph display them on the left and right y-axes, ensuring proper scaling and no overlap of data. How can I implement this functionality?


# Final code for part 2a:

```
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib.ticker import MaxNLocator

def plot_water_quality_characteristic(csv_file, characteristic_name):
    # Read the CSV file into a DataFrame
    df = pd.read_csv(csv_file)
    
    # Clean up the 'CharacteristicName' column by stripping extra spaces and converting to lowercase
    df['CharacteristicName'] = df['CharacteristicName'].str.strip().str.lower()
    
    # Check if the characteristic name exists in the dataset (case insensitive)
    if characteristic_name.lower() not in df['CharacteristicName'].unique():
        print(f"Warning: '{characteristic_name}' not found in the dataset.")
        print("Available characteristics:", df['CharacteristicName'].unique())  # Print available characteristics
        return
    
    # Filter the data for the desired characteristic (case insensitive)
    filtered_df = df[df['CharacteristicName'] == characteristic_name.lower()]
    
    # Check if the filtered DataFrame is empty
    if filtered_df.empty:
        print(f"No data available for {characteristic_name}.")
        return
    
    # Convert 'ActivityStartDate' to datetime format (use .loc to avoid the SettingWithCopyWarning)
    filtered_df.loc[:, 'ActivityStartDate'] = pd.to_datetime(filtered_df['ActivityStartDate'], errors='coerce')
    
    # Drop rows where 'ActivityStartDate' or 'ResultMeasureValue' are NaN
    filtered_df = filtered_df.dropna(subset=['ActivityStartDate', 'ResultMeasureValue'])
    
    # Ensure 'ResultMeasureValue' is numeric
    filtered_df.loc[:, 'ResultMeasureValue'] = pd.to_numeric(filtered_df['ResultMeasureValue'], errors='coerce')
    
    # Remove rows where 'ResultMeasureValue' is NaN after conversion
    filtered_df = filtered_df.dropna(subset=['ResultMeasureValue'])
    
    # Sort by date to ensure the lines are in the correct order
    filtered_df = filtered_df.sort_values('ActivityStartDate')
    
    # Check if there's any data for the filtered characteristic
    if filtered_df.empty:
        print(f"No valid data available for {characteristic_name}.")
        return
    
    # Plot setup
    plt.figure(figsize=(12,6))

    # Group by site and plot each site's data with a different color
    for site, group in filtered_df.groupby('MonitoringLocationIdentifier'):
        plt.plot(group['ActivityStartDate'], group['ResultMeasureValue'], label=site)
    
    # Customize the plot
    plt.title(f'{characteristic_name} Over Time')
    plt.xlabel('Time')
    plt.ylabel(f'{characteristic_name} Value')
    
    # Dynamically adjust the y-axis step size based on the range of values
    min_value = filtered_df['ResultMeasureValue'].min()
    max_value = filtered_df['ResultMeasureValue'].max()
    value_range = max_value - min_value
    
    # Set step size based on data range
    step_size = max(1, value_range / 10)  # Step size should be at least 1
    
    # Ensure that the step size is between 1 and 10
    step_size = min(10, max(1, step_size))  # Clamp the step size between 1 and 10
    
    # Generate valid steps list between 1 and 10
    steps = [i for i in range(1, 11)]  # Valid steps list for MaxNLocator

    # Plot the y-axis ticks
    plt.gca().yaxis.set_major_locator(MaxNLocator(integer=False, prune='both', steps=steps))
    
    # Display legend and other plot elements
    plt.legend(title='Monitoring Sites', loc='upper left', bbox_to_anchor=(1, 1))
    plt.xticks(rotation=45)
    plt.grid(True)
    
    # Display the plot
    plt.tight_layout()
    plt.show()

# Example usage: Prompt the user for the characteristic name
while True:
    characteristic = input("Enter the water quality characteristic (e.g., pH, nitrate, etc.): ")
    plot_water_quality_characteristic('narrowresult.csv', characteristic)
    user_input = input("Would you like to enter another characteristic? (yes/no): ")
    if user_input.lower() != 'yes':
        break
```





# Part 3 - Streamlit

## Prompt 1

Goal: Develop a Streamlit app for uploading two water quality databases, filtering by contaminant, date, and value range, then displaying a map and trend graph.

Model: ChatGPT-4

Prompt:

"In this section your goal is to develop a Streamlit app that allows the user to upload both
databases used in Part 1 and 2, to search for a contaminant in the databases. Once a
contaminant has been selected you should be able to define the range of values and dates that
you want to show. After modifying the ranges, update the map showing the location of the

stations with the contaminant within that range and measured during the time frame. It should
also show you a trend over time of the contaminant in all the stations shown.

b. Ask your preferred LLM AI to help you generate the app for streamlit and copy and
paste the result under the streamlit_app.py file. You will be able to run the app as soon
as it is saved."

## Prompt 2

Goal: Generate a Streamlit app that loads and filters the water quality datasets, and plots data accordingly.

Model: ChatGPT-4

Prompt:

"can you generate a streamlit app for me? I need it to load the water quality datasets (station and narrowresult) and let me filter by a contaminant, date, and value range. Then display a map and a trend graph of the filtered data."

## Prompt 3

Goal: Understand how to install dependencies when using GitHub.

Model: ChatGPT-4

Prompt:

"how do i install the dependencies if im using github. can i save the github to my computer manually?"

## Prompt 4

Goal: Ask whether dependencies can be specified directly in a .py file.

Model: ChatGPT-4

Prompt:

"can i type the dependencies into the .py file i created?"

## Prompt 5

Goal: Clarify how to install packages when using GitHub’s online interface.

Model: ChatGPT-4

Prompt:

"im using github online"

## Prompt 6

Goal: Ask how to define dependencies in requirements.txt on GitHub online.

Model: ChatGPT-4

Prompt:

"how do i type the dependencies into requirements.txt if im using github online?"

## Prompt 7

Goal: Clarify where to run the command to install dependencies using pip.

Model: ChatGPT-4

Prompt:

"where do i type this? in streamlit? pip install -r requirements.txt"

## Prompt 8

Goal: Follow up on where to run pip commands when using GitHub’s online interface.

Model: ChatGPT-4

Prompt:

"im using github online, where do i type this?"

## Prompt 9

Goal: Ask whether CSV files should be uploaded to GitHub for the app to access them.

Model: ChatGPT-4

Prompt:

"should i upload the csv file to github?"

## Prompt 10

Goal: Report a FileNotFoundError when trying to read a CSV in the Streamlit app.

Model: ChatGPT-4

Prompt:

"FileNotFoundError: [Errno 2] No such file or directory: 'path_to_database1.csv'"

## Prompt 11

Goal: Confirm and provide the actual file path for one of the CSVs being used.

Model: ChatGPT-4

Prompt:

"this is the path: narrowresult.csv"

## Prompt 12

Goal: Request updated Streamlit code incorporating all the fixes discussed.

Model: ChatGPT-4

Prompt:

"can you provide a code with all of these changes"

## Prompt 13

Goal: Ask how to verify where the .csv files are actually located for the app to read them.

Model: ChatGPT-4

Prompt:

"how do i verify where the .csv are located?"

## Prompt 14

Goal: Clarify the CSV path for debugging the file loading error.

Model: ChatGPT-4

Prompt:

"this is the path: narrowresult.csv"

## Prompt 15

Goal: Report the deprecation of st.cache and ask for updated usage.

Model: ChatGPT-4

Prompt:

"st.cache is deprecated and will be removed soon. Please use one of Streamlit's new caching commands, st.cache_data or st.cache_resource."

## Prompt 16

Goal: Report an error traceback when attempting to run the app.

Model: ChatGPT-4

Prompt:

"FileNotFoundError: [Errno 2] No such file or directory: 'path_to_database1.csv'"

# Final code for part 2b:

```
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib.ticker import MaxNLocator

def plot_water_quality_characteristic(csv_file, characteristic_name):
    # Read the CSV file into a DataFrame
    df = pd.read_csv(csv_file)
    
    # Clean up the 'CharacteristicName' column by stripping extra spaces and converting to lowercase
    df['CharacteristicName'] = df['CharacteristicName'].str.strip().str.lower()
    
    # Check if the characteristic name exists in the dataset (case insensitive)
    if characteristic_name.lower() not in df['CharacteristicName'].unique():
        print(f"Warning: '{characteristic_name}' not found in the dataset.")
        print("Available characteristics:", df['CharacteristicName'].unique())  # Print available characteristics
        return None
    
    # Filter the data for the desired characteristic (case insensitive)
    filtered_df = df[df['CharacteristicName'] == characteristic_name.lower()]
    
    # Check if the filtered DataFrame is empty
    if filtered_df.empty:
        print(f"No data available for {characteristic_name}.")
        return None
    
    # Convert 'ActivityStartDate' to datetime format (use .loc to avoid the SettingWithCopyWarning)
    filtered_df.loc[:, 'ActivityStartDate'] = pd.to_datetime(filtered_df['ActivityStartDate'], errors='coerce')
    
    # Drop rows where 'ActivityStartDate' or 'ResultMeasureValue' are NaN
    filtered_df = filtered_df.dropna(subset=['ActivityStartDate', 'ResultMeasureValue'])
    
    # Ensure 'ResultMeasureValue' is numeric
    filtered_df.loc[:, 'ResultMeasureValue'] = pd.to_numeric(filtered_df['ResultMeasureValue'], errors='coerce')
    
    # Remove rows where 'ResultMeasureValue' is NaN after conversion
    filtered_df = filtered_df.dropna(subset=['ResultMeasureValue'])
    
    # Sort by date to ensure the lines are in the correct order
    filtered_df = filtered_df.sort_values('ActivityStartDate')
    
    return filtered_df

def plot_dual_axis(csv_file, characteristic_1, characteristic_2):
    # Plot setup
    fig, ax1 = plt.subplots(figsize=(12, 6))

    # Plot the first characteristic (left y-axis)
    filtered_df_1 = plot_water_quality_characteristic(csv_file, characteristic_1)
    if filtered_df_1 is None:
        return  # Exit if no data for characteristic_1
    
    ax1.set_xlabel('Time')
    ax1.set_ylabel(f'{characteristic_1.capitalize()} Value', color='tab:blue')
    ax1.plot(filtered_df_1['ActivityStartDate'], filtered_df_1['ResultMeasureValue'], label=f'{characteristic_1.capitalize()}', color='tab:blue')
    ax1.tick_params(axis='y', labelcolor='tab:blue')
    
    # Create a second y-axis (right side)
    ax2 = ax1.twinx()
    
    # Plot the second characteristic (right y-axis)
    filtered_df_2 = plot_water_quality_characteristic(csv_file, characteristic_2)
    if filtered_df_2 is None:
        return  # Exit if no data for characteristic_2
    
    ax2.set_ylabel(f'{characteristic_2.capitalize()} Value', color='tab:red')
    ax2.plot(filtered_df_2['ActivityStartDate'], filtered_df_2['ResultMeasureValue'], label=f'{characteristic_2.capitalize()}', color='tab:red')
    ax2.tick_params(axis='y', labelcolor='tab:red')
    
    # Customize the plot
    plt.title(f'{characteristic_1.capitalize()} vs {characteristic_2.capitalize()} Over Time')
    ax1.legend(loc='upper left')
    ax2.legend(loc='upper right')
    plt.xticks(rotation=45)
    plt.grid(True)

    # Display the plot
    plt.tight_layout()
    plt.show()

# Example usage: Prompt the user for two characteristics to plot
while True:
    characteristic_1 = input("Enter the first water quality characteristic (e.g., pH, nitrate, etc.): ")
    characteristic_2 = input("Enter the second water quality characteristic (e.g., pH, nitrate, etc.): ")
    
    plot_dual_axis('narrowresult.csv', characteristic_1, characteristic_2)
    
    user_input = input("Would you like to enter another set of characteristics? (yes/no): ").strip()
    if user_input.lower() != 'yes':
        break
```

Conclusion:

Lab 10 offered an engaging hands-on experience in using Python and AI tools to analyze and visualize water quality data. By working with real datasets from the USGS, we learned how to clean, filter, and display meaningful environmental information using the Pandas library and data visualization tools. Through the guidance of a large language model (LLM), we efficiently built Python functions for mapping station locations and plotting trends in contaminants over time. The ability to integrate AI assistance into the programming process not only streamlined development but also demonstrated how these technologies can enhance accuracy and problem-solving in environmental engineering.

A major takeaway from this lab is the practical application of data science skills in building user-friendly tools for environmental monitoring. By deploying a working Streamlit app, we practiced full-stack data app development—from data handling and filtering to frontend deployment using GitHub and Streamlit Cloud. These skills are directly transferable to real-world scenarios where environmental data needs to be interpreted and shared with stakeholders. The lab reinforced critical concepts in data visualization, coding, and web deployment, while highlighting how AI can serve as a collaborative tool in solving complex engineering problems.















Welcome to the BAE310LAB10 wiki!
# BAE310LAB10
# Final code for part 1:
```
import pandas as pd
import folium

def load_and_filter_sites(file_path):
    df = pd.read_csv(file_path, dtype=str)  # Read everything as string first

    # Convert lat/lon to numeric (may contain missing or invalid data)
    df['LatitudeMeasure'] = pd.to_numeric(df['LatitudeMeasure'], errors='coerce')
    df['LongitudeMeasure'] = pd.to_numeric(df['LongitudeMeasure'], errors='coerce')

    # Filter for water quality monitoring sites (optional: depends on your use case)
    # For now, we'll just remove duplicates by location name + lat/lon
    unique_sites = df.drop_duplicates(subset=['MonitoringLocationName', 'LatitudeMeasure', 'LongitudeMeasure'])

    # Drop rows with missing coordinates
    unique_sites = unique_sites.dropna(subset=['LatitudeMeasure', 'LongitudeMeasure'])

    return unique_sites

def plot_sites_on_map(sites_df):
    # Make sure the dataframe isn't empty
    if sites_df.empty:
        raise ValueError("No valid monitoring sites to plot.")

    # Center the map around the mean location
    m = folium.Map(
        location=[sites_df['LatitudeMeasure'].mean(), sites_df['LongitudeMeasure'].mean()],
        zoom_start=6
    )

    # Add markers for each site
    for _, row in sites_df.iterrows():
        folium.Marker(
            location=[row['LatitudeMeasure'], row['LongitudeMeasure']],
            popup=row['MonitoringLocationName']
        ).add_to(m)

    return m

# Example usage:
file_path = "station.csv"  # Update this to match your file name if needed
sites = load_and_filter_sites(file_path)
map_display = plot_sites_on_map(sites)
map_display
```

# Final code for part 2a:

```
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib.ticker import MaxNLocator

def plot_water_quality_characteristic(csv_file, characteristic_name):
    # Read the CSV file into a DataFrame
    df = pd.read_csv(csv_file)
    
    # Clean up the 'CharacteristicName' column by stripping extra spaces and converting to lowercase
    df['CharacteristicName'] = df['CharacteristicName'].str.strip().str.lower()
    
    # Check if the characteristic name exists in the dataset (case insensitive)
    if characteristic_name.lower() not in df['CharacteristicName'].unique():
        print(f"Warning: '{characteristic_name}' not found in the dataset.")
        print("Available characteristics:", df['CharacteristicName'].unique())  # Print available characteristics
        return
    
    # Filter the data for the desired characteristic (case insensitive)
    filtered_df = df[df['CharacteristicName'] == characteristic_name.lower()]
    
    # Check if the filtered DataFrame is empty
    if filtered_df.empty:
        print(f"No data available for {characteristic_name}.")
        return
    
    # Convert 'ActivityStartDate' to datetime format (use .loc to avoid the SettingWithCopyWarning)
    filtered_df.loc[:, 'ActivityStartDate'] = pd.to_datetime(filtered_df['ActivityStartDate'], errors='coerce')
    
    # Drop rows where 'ActivityStartDate' or 'ResultMeasureValue' are NaN
    filtered_df = filtered_df.dropna(subset=['ActivityStartDate', 'ResultMeasureValue'])
    
    # Ensure 'ResultMeasureValue' is numeric
    filtered_df.loc[:, 'ResultMeasureValue'] = pd.to_numeric(filtered_df['ResultMeasureValue'], errors='coerce')
    
    # Remove rows where 'ResultMeasureValue' is NaN after conversion
    filtered_df = filtered_df.dropna(subset=['ResultMeasureValue'])
    
    # Sort by date to ensure the lines are in the correct order
    filtered_df = filtered_df.sort_values('ActivityStartDate')
    
    # Check if there's any data for the filtered characteristic
    if filtered_df.empty:
        print(f"No valid data available for {characteristic_name}.")
        return
    
    # Plot setup
    plt.figure(figsize=(12,6))

    # Group by site and plot each site's data with a different color
    for site, group in filtered_df.groupby('MonitoringLocationIdentifier'):
        plt.plot(group['ActivityStartDate'], group['ResultMeasureValue'], label=site)
    
    # Customize the plot
    plt.title(f'{characteristic_name} Over Time')
    plt.xlabel('Time')
    plt.ylabel(f'{characteristic_name} Value')
    
    # Dynamically adjust the y-axis step size based on the range of values
    min_value = filtered_df['ResultMeasureValue'].min()
    max_value = filtered_df['ResultMeasureValue'].max()
    value_range = max_value - min_value
    
    # Set step size based on data range
    step_size = max(1, value_range / 10)  # Step size should be at least 1
    
    # Ensure that the step size is between 1 and 10
    step_size = min(10, max(1, step_size))  # Clamp the step size between 1 and 10
    
    # Generate valid steps list between 1 and 10
    steps = [i for i in range(1, 11)]  # Valid steps list for MaxNLocator

    # Plot the y-axis ticks
    plt.gca().yaxis.set_major_locator(MaxNLocator(integer=False, prune='both', steps=steps))
    
    # Display legend and other plot elements
    plt.legend(title='Monitoring Sites', loc='upper left', bbox_to_anchor=(1, 1))
    plt.xticks(rotation=45)
    plt.grid(True)
    
    # Display the plot
    plt.tight_layout()
    plt.show()

# Example usage: Prompt the user for the characteristic name
while True:
    characteristic = input("Enter the water quality characteristic (e.g., pH, nitrate, etc.): ")
    plot_water_quality_characteristic('narrowresult.csv', characteristic)
    user_input = input("Would you like to enter another characteristic? (yes/no): ")
    if user_input.lower() != 'yes':
        break
```

