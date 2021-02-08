Our objective is to calculate the area occupied by each class.

### Mathematical background

In our application, the GMM algorithm assigns a label to each ozone profile in UKESM1. The area occupied by all of the profiles in class _k_ is given by:

<img src="https://render.githubusercontent.com/render/math?math=A_k=\Sigma_{j \in k}R^2\cos(\theta_j)\Delta x \Delta y">,

where _R_ is the radius of the Earth, the cosine is a function of latitude, and the deltas indicate the grid cell size. Here we assume that the grid is uniform. (We should check this assumption). We can move the factors that are uniform out of the calculation:

<img src="https://render.githubusercontent.com/render/math?math=A^{\prime} = \frac{A_k}{R^2 \Delta x \Delta y}=\Sigma_{j \in k}\cos(\theta_j)">, 

producing a dimensionless measure of area. So to calculate the relative area occupied by each class, we can sum up the latitude cosines of each profile. 

### Implementing this change in python

In order to carry out this calculation, we can still use the Pandas `groupby` function. First, we will need to add a column to our data frames. Specifically, we need to add a column that is the cosine of latitude. We will need to use `groupby` and possibly `sum`. Our objective is to sum the latitude cosines up for all the profiles in a given group. There are some suggestions on this page:

[https://www.firstpythonnotebook.org/groupby/](https://www.firstpythonnotebook.org/groupby/)

(Be sure to check whether the input argument to the cosine function needs to be in radians or degrees! Convert apporpriately.)