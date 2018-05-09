## MMLE
The current version supports MMLE algorithm and unidimension two parameter
IRT model. 

There is no regularization in alpha and beta estimation. Therefore, the default
algorithm uses boundary on the parameter to prevent over-fitting and deal with
extreme cases where almost all responses to the item is right.

The unit test code shows that when there are discriminative items to anchor theta, then the model converges reasonably well to the true value.

## Theta estimation
The package offers two methods to estimate theta, given item parameters: Bayesian and MLE. <br>
The estimation procedure is quite primitive. For examples, see the test case.  

## Three parameter
There is a backdoor to specify the guess parameter but there
is not active estimation. User can provide item specific guess parameter by passing "in_guess_param" parameter. For more details, see the source code


## Default Config
## Exposed
The theta paramter range from [-4,4] and a step size of 0.8 by default.

Alpha is bounded by [0.25,2] and beta is bounded by [-2,2]


Guess parameter is set to 0 by default, but one could supply a dictionary with eid as key and c as value.


## Hidden
The default solver is L-BFGS-G. 

The default max iteration is 10.

The stop condition threshold is 1e-3 by default. The stop condition looks at the geometric mean of the likelihood, which is data size independent.
