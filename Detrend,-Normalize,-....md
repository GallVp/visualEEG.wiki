Following basic operations are applied to each channel individually. If there are more than one epochs, these operations are applied to each epoch seperately.
## Detrend
This applies the MATLAB's [detrend](https://mathworks.com/help/matlab/ref/detrend.html) operation to channels. Two detrending options are available: constant and linear. 
## Normalize
This operation subtracts the mean from each channel and divides by the standard deviation of the channel.
Y<sub>i</sub> = [X<sub>i</sub> - mean(X<sub>i</sub>)] / std(X<sub>i</sub>), where X<sub>i</sub> is the ith channel and Y<sub>i</sub> is the normalized ith channel.
## Abs
Y<sub>i</sub> = | X<sub>i</sub> |, where X<sub>i</sub> is the ith channel and Y<sub>i</sub> is the absolute of the ith channel.
## Remove Common Mode
This operation removes the common mode signal riding on all the channels. Y = X &times; (I<sub>N</sub> - 1<sub>N</sub>/N), where X is a matrix with N channels across columns and Y has channels with common mode removed. I<sub>N</sub> is a N &times; N identity matrix and 1<sub>N</sub> is a N &times; N matrix with all entries equal to 1.