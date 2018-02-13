The class for fitting O-C according to different models: LiTE for the 3rd and also the 4th body,
combination of mass-transfer and LiTE for the 3rd and also the 4th body, apsidal motion and
models based on [Agol et al. (2005)](http://adsabs.harvard.edu/abs/2005MNRAS.359..567A).

## Initialization
### ``OCFit.OCFit(t, oc, err = [ ])``
For initialization these classes, it is necessary to give observed times of minima (O) and
the values of O-C. The values of O-C could be obtained using the classes [FitLinear and FitQuad](https://github.com/pavolgaj/OCFit/wiki/FitLinear-and-FitQuad).
It is also possible to set the errors of O-C.

|Parameter|Type|Description|
|-----|-----|----|
|**t**|numpy.array or list|Observed times of minima.|
|**oc**|numpy.array or list|Values of O-C in days.|
|**err**|numpy.array or list, optional|Errors of O-C.|
