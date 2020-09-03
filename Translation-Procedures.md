This page gives a quick reference on common translations between R and Python
## Stylistic Choices
Stylistic choices are translations we make that are very much a matter of opinion. It is important to follow these guidelines for the sake of having a coherent library.
* ... in R becomes *args in the function definition
* . in variable names and functions(i.e., qr.fit) becomes _ (i.e., qr_fit)
* Named list in R becomes dict in python
## Function/library switches
* `cbind(x,y)` -> `np.concatinate((x,y), axis = 1)`
* `rbind(x,y)` -> `np.concatinate((x,y), axis = 0)`
* `x%*%y` -> `np.matmul(x,y)`
* `qnorm(p)` -> `scipy.stats.norm.ppf(p)`
* `dnorm(x0)` -> `scipy.stats.norm.pdf(x0)`
* `pnorm(q)` -> `scipy.stats.norm.cdf(q)`
* `*t(x)` -> `scipy.stats.t.*(x)`