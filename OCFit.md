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

## Setting the parameters for fitting
### ``OCFit.OCFit.?``
It is necessary to set some parameters of model and fitting routine after initialization.
They are mainly the limits and steps of parameters, values of fixed parameters, the list of
parameters for fitting and model of O-C which will be used for fitting.

|Parameter|Type|Description|
|-----|-----|----|
|**limits**|dictionary|Limits of fitted parameters. It is necessary to set the list with lower and upper limit for each fitted parameter. The names of parameters are said in description of specific model.|
|**steps**|dictionary|Steps of fitted parameters. It is necessary to set the size of step for each fitted parameter. The names of parameters are said in description of specific model.|
|**fit_params**|list|The list of parameters which will be fitted. The names of parameters are said in description of specific model.|
|**params**|dictionary, optional|The values of fixed parameters. The names of parameters are said in description of specific model.|
|**model**|string, optional|Setting model which will be used for fitting of O-C. The name of model is same as name of function for calculation it. The default model is LiTE3.|

## Working with weights of data points
If it is possible, it is better to work directly with errors of data points and no with weights!
In the case of work with weight (_w_), the errors could be compute as _1/w_. But in many cases,
these errors are really over-estimated.

During working with weights is very good to follow these instruction:
1. during initialization set errors as _1/w_
2. fitting using FitGA
3. re-normalization of errors using AddWeight
4. fitting by MC method using FitMCMC
5. in the saving data by function SaveRes enter the weights in parameter ``weight``
6. in the plotting figures enter weights in parameter ``weight`` and eventually use also ``trans_weight = True``