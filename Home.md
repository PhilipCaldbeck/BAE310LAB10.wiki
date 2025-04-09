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