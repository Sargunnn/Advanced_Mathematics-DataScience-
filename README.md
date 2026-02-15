Assignment Overview

This code learns the parameters of a probability density function after applying a roll-number-based nonlinear transformation to air quality data.
Feature used: NO₂ concentration
Dataset: India Air Quality Dataset (Kaggle)

Methodology
Step 1: Roll Number Based Parameters

Roll Number: 102303367

a_r = 0.05 × (r % 7)
b_r = 0.3 × ((r % 5) + 1)

For r = 102303367:

a_r = 0.1
b_r = 0.9

Step 2: Nonlinear Transformation

Each data point x is transformed as:
z = x + a_r × sin(b_r × x)
This introduces a roll-number-dependent nonlinear perturbation.

Step 3: Probability Density Function

We estimate parameters of the function:
p(z) = c × exp( -lambda × (z - mu)^2 )
Where:
lambda controls spread
mu is the mean
c is the scaling constant
Parameters are learned using Maximum Likelihood Estimation with L-BFGS-B optimization.

⚙️ Technologies Used

Python
NumPy
Pandas
Matplotlib
SciPy

📊 Output

Learned parameters (lambda, mu, c)
Histogram of transformed data
Estimated probability density curve

🎯 Key Idea

The roll number directly influences the transformation parameters, ensuring each student obtains a unique modified distribution before density estimation.
