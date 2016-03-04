## Real data set
### NOAA dataset

In this project, _**NOAA**_ dataset has been used for real dataset evaluation, which is downloaded from [NOAA (National Oceanic and Atmospheric Administration)](http://www.noaa.gov). Since dataset has many attributes, we reduce and convert some attributes.

After tuning the dataset, the dataset consists of time, latitude, and longitude. The below table shows the range of each dimension.

Dimension | Range
----------|------------------------
Time      | 0.000001   ~ 0.113025
Latitude  | 0.000000   ~ 0.180000
Longitude | 0.000000   ~ 0.360000 


However, **Time** has the different _Max Range_ depends on the data size. The following table shows such information.

Indexed data size | Max Range
------------------|------------
1,000,000         | 0.002522
2,000,000         | 0.011917
4,000,000         | 0.031116
8,000,000         | 0.061605
>= 16,000,000     | 0.113025

#### Generate queries for NOAA dataset

Selection Ratio(%) | 1m  | 2m  | 4m  | 8m  | 16m | 32m | 40m  |
-------------------|-----|-----|-----|-----|-----|-----|------|
0.1                | 0.1 | 0.1 | 0.1 | 0.1 | 0.1 | 0.1 | 0.1  |
1                  | 0.21| 0.24| 0.22| 0.21| 0.21| 0.21| 0.21 |

Selection Ratio(%) |  40m   |
-------------------|--------|
0.01               |  0.0495|
0.05               |  0.08  |
0.25               |  0.1   |
0.1                |  0.167 |
0.5                |  0.167 |
1                  |  0.21  |
1.25               |  0.225 |
3                  |  0.295 |
5                  |  0.348 |
6.25               |  0.37424|
8                  |  0.4073|
10                 |  0.44  |
15                 |  0.505 |
20                 |  0.555 |
Selection Ratio(%) |  40m   |
-------------------|--------|
0.01               |  0.0495|
0.05               |  0.08  |
0.25               |  0.1   |
0.1                |  0.167 |
0.5                |  0.167 |
1                  |  0.21  |
1.25               |  0.225 |
3                  |  0.295 |
5                  |  0.348 |
6.25               |  0.37424|
8                  |  0.4073|
10                 |  0.44  |
15                 |  0.505 |
20                 |  0.555 |
