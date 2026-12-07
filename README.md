# lin_reg_p1
an introductory level project to learn the concepts of linear regression, how changing the epochs and learning rate can significantly change how first the convergence occurs for the model
 instead of extracting online data, because my main purpose was to understand the working of the linear regression model, I decided to simulate my own data with the help of the random method in the NumPy library.

What we did was first create random values for hours from 0 to 12 and for 100 students, using `np.random.uniform(0, 12, 100)`, which ensured that the r's were distributed uniformly and randomly. The marks were then calculated with the help of a simple mathematical equation, which was: marks = 40 + 5 × hours + noise. We assume that for a person who did not study at all, the minimum mark is 40. At the same time, every single hour, it increases the total marks by 5.

Since I did not want it to be extremely idealized and a simple straight linear equation, I added some noise as well, which is random values, because obviously, in any real-world situation, the marks are not always proportional to the hours that you study. It is a very real thing. A lot of factors, such as luck, sleep, and your temperament at the exam time, also factored in, which is why I added noise.

Noise was calculated with the help of `np.random.normal(0, 12, 100)`. How the normal is different from random, from uniform, is that normal takes values from a normal distribution, or a Gaussian/bell curve, which ensures that the numbers are distributed randomly from 0 on both sides, negative and positive, whereas for uniform, it was only positive. 
The plotting was done with the help of `np.dot.scatter`. Scatter was done with the help of `plt.dot.scatter`, `r`, `marks`. We used `scatter` because `scatter` simply creates a dotted graph which has all the different points.

Then we actually created our own model. We first took a random value for slope and intercept, set with the help of `np.random.randn`, because `randn` takes a single random value which is around zero.

Then we took epochs, which was the number of times the entire loop was going to run. We ran a `for` loop for all the epochs, that is, all the number of transitions, all the number of iterations. We improved the value of the slope and the intercept one by one. The new slope is equal to old slope minus learning times del of loss function by del of slope itself.

Essentially, we are going towards the minimum of the slope. We are trying to minimize the loss function with respect to the slope, and similarly for the intercept as well. 
