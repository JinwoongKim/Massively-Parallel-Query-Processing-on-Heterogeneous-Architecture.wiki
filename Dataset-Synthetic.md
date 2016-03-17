## Synthetic data set
#### Generate random numbers
Since it's tricky to find a large scale real dataset, we generate random floats using cuRAND program(`generator/cuRAND.cu`) for large scale and high dimension dataset evaluations. _(It takes around 11 sec to generate a 120 million three-dimensional dataset (float))_

