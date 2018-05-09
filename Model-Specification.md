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