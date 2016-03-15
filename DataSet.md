## Real data set
### NOAA dataset

In this project, _**NOAA**_ dataset has been used for real dataset evaluation, which is downloaded from [NOAA (National Oceanic and Atmospheric Administration)](http://www.noaa.gov). Since dataset has many attributes, we eliminate and convert some attributes.

![NOAA](http://ebcconline.com/yourvoice/wp-content/uploads/2013/08/NOAA-Transparent-Logo.png)


## Synthetic data set
#### Generate random numbers
Since it's tricky to find a large scale real dataset, we generate random floats using cuRAND program(`generator/cuRAND.cu`) for large scale and high dimension dataset evaluations. 

![cuRAND](https://developer.nvidia.com/sites/default/files/akamai/cuda/images/cuRandImage.png)