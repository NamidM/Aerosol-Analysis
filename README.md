# Satellite Climatology: Remote Sensing of a Changing Climate: Exercises - Final task
## Climatological analysis of global aerosol patterns, seasonal cycles, trends and anomalies

Namid Marxen (2490060)


```python
# import relevant modules first
import xarray as xr
import matplotlib.pyplot as plt
import cartopy.crs as ccrs
from trend_calculation import xr_trend as trend

# define the path to the data
dataDir = "data/"

# open the data
ds = xr.open_dataset(dataDir+"2001_2020_modis_monthly_l3_teaching.nc", engine="netcdf4")
ds
```


<pre>&lt;xarray.Dataset&gt;
Dimensions:    (time: 228, latitude: 180, longitude: 360)
Coordinates:
  * time       (time) datetime64[ns] 2001-01-15 2001-02-15 ... 2020-12-15
  * latitude   (latitude) float32 89.5 88.5 87.5 86.5 ... -87.5 -88.5 -89.5
  * longitude  (longitude) float32 -179.5 -178.5 -177.5 ... 177.5 178.5 179.5
Data variables:
    CLF        (time, latitude, longitude) float64 ...
    DER        (time, latitude, longitude) float64 ...
    LWP        (time, latitude, longitude) float64 ...
    IWP        (time, latitude, longitude) float64 ...
    CTT        (time, latitude, longitude) float64 ...
    CTH        (time, latitude, longitude) float64 ...
    AOD        (time, latitude, longitude) float64 ...</pre>

```python
# Define helper function for plotting
def plot_fig(subnum, data, vmin, vmax, title, cmap=None):
    ax = fig.add_subplot(subnum, projection=ccrs.Robinson())
    ax.coastlines()
    im = ax.pcolormesh(ds.longitude, ds.latitude, data, transform=ccrs.PlateCarree(), vmin=vmin, vmax=vmax, cmap=cmap)
    plt.colorbar(im)
    plt.title(title)


# Plot mean AOD
fig = plt.figure(figsize=(15, 5))
plot_fig(121, ds.AOD.mean('time'), 0, 1, "Mean of AOD")

# Plot std of AOD
plot_fig(122, ds.AOD.std('time'), 0, 1, "Standard deviation of AOD")
plt.show()

# Get seasonal averages
month_length = ds.time.dt.days_in_month
weights = (
    month_length.groupby("time.season") / month_length.groupby("time.season").sum()
)
ds_weighted = (ds * weights).groupby("time.season").sum(dim="time")

# Create the figure and axes
fig, axs = plt.subplots(nrows=2, ncols=2, subplot_kw={'projection': ccrs.Robinson()}, figsize=(22, 8))
fig.subplots_adjust(wspace=-0.5, hspace=0.2)

# Loop over the seasons
for i, season in enumerate(("DJF", "MAM", "JJA", "SON")):
    season_data = ds_weighted.sel(season=season)
    ax = axs.flat[i]
    ax.coastlines()
    im = ax.pcolormesh(ds_weighted.longitude, ds_weighted.latitude, season_data['AOD'], transform=ccrs.PlateCarree(), vmin=0, vmax=1)
    ax.set_title("AOD , Season: " + season)

# Add a shared colorbar
cbar_ax = fig.add_axes([0.25, 0.95, 0.5, 0.03])  # Adjust the position and size of the colorbar
cbar = fig.colorbar(im, cax=cbar_ax, orientation='horizontal', pad=1)
plt.show()
```


    
![png](final_submission_files/final_submission_2_1.png)
    



    
![png](final_submission_files/final_submission_2_2.png)
    


# Analyis of AOD
For this task I plot the mean AOD over all time in the dataset and the standard deviation to see notable exeptions.
Additionally I plot the seasonal averages of AOD (for the 4 seaons).

## Results from mean/std AOD
From the mean AOD we can observe that there are regions where there is a constant AOD.
This is the case for the Sahara desert, where you can observe the dust being blown over the ocean.

Furthermore, in India, China and South-East Asia in general, can be seen a high amount of aerosols.
This can be explained by polutants created by human activity (e.g. factories etc.).

In the lower part of the pacific ocean can also be seen an increase in AOD.
This is due to salt being elevated from the ocean water. 

From the standard deviation we can see that there is a lot of variation in the central africa region.
This can be explained by forest fires, as they do not occur at a regular pase.

## Results from sesional AOD

From the analysis of the seasional AOD you can also get some interesting results.
In JJA (june, july, august) you can see large amounts of AOD in central Africa.
The reason for this are forest fires which occur during this time in the region.

Furthermore there seems to be more aerosols in summer compared to the rest of the year in general. 
Especially in the area below saudi arabia, India, China and central Africa.


```python
# Trend analysis of AOD

from trend_calculation import xr_trend as trend

ds_trend = trend(ds['AOD'])
ds_trend = ds_trend.slope.where(ds_trend.pval > 0.05)
fig = plt.figure(figsize=(15, 5))
plot_fig(121, ds_trend, -0.00001, 0.00001, "AOD trend", plt.get_cmap('RdBu_r'))
plt.show()
```


    
![png](final_submission_files/final_submission_4_0.png)
    


# Trend analyis of AOD
I plot the trend of AOD by looking at significant changes (P-val over 0.05) and plotting the rate of change (slope).

In the trend analysis of AOD you can observe a few aspects:
First, you can see that there is a reduction of AOD in south america [1], explained by a reduction of burning in the area.
In recent years the number of forest firest has greatly decreased which is why there can be seen a large reduction.

Furthermore we can observe a strong increase in the south of Saudi Arabia [2].

Also, there can be seen a slight reduction in the regions of north america and central Europe, explained by the implementation of measures that have effects on a cleaner air quality [2].

Additionally, there is a trend in the western central region of Africa where an increase can be observed. This is explained by an increase of smoke particles in the region [3].


[1] Andela, Niels, et al. "A human-driven decline in global burned area." Science 356.6345 (2017): 1356-1362.

[2] Pozzer, A., et al. "AOD trends during 2001–2010 from observations and model simulations." Atmospheric Chemistry and Physics 15.10 (2015): 5521-5535.

[3] Boiyo, Richard, et al. "Climatological analysis of aerosol optical properties over East Africa observed from space-borne sensors during 2001–2015." Atmospheric environment 152 (2017): 298-313.


```python
# Calculate anomalies

anom = ds.AOD.groupby('time.month') - ds.AOD.groupby('time.month').mean('time')
s_a = (anom - anom.mean('time')) / anom.std('time')

anomaly_data = s_a.sel(time=slice("2020-03-01", "2020-05-31")).mean('time')

fig = plt.figure(figsize=(15, 5))
plot_fig(111, anomaly_data, -2.5, 2.5, "Anomaly for MAM in year 2020", plt.get_cmap('RdBu_r'))
plt.show()
```



    
![png](final_submission_files/final_submission_6_1.png)
    


# Analysis of AOD anomaly in MAM of 2020
For this analysis I compare the average of the AOD over all time to the AOD during the MAM season in 2020 (the time where there were a lot of lockdowns) and plot the normalized difference.

## Did the COVID lockdown lead to a reduction in AOD?
You can clearly see a significant decrease in aerosols in most of the world.
For example in norh america (USA) and central europa as well as China has a clear reduction in AOD.
There are some expeptions to this decrease, for example in spain or south east asia (Vietnam, Kambodcha, Thailand...) as well as the north west of south america.

## Discussion: Trend removal necessary for more accurate results?
Additional trend removal would be important, as we are comparing the results of MAM of 2020 to the general mean.
The trend in the change of aerosols in general is averaged over the timespan, which is why a normal situation in 2020 might look different from a normal situation at the beginning of the data time.
By not removing the trend you can clearly see that the nothern pacific seems to experience an increase in AOD.
This was also observed by the trend analysis from before.
