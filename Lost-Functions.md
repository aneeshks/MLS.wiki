1) Linear Regression

Hypothesis: hQ(x) = Q0 + Q1X

Parameters: Q0, Q1 

Cost function: J(Q0, Q1) = {(1/2m)*sigma[1,m](h(Q)(xi) - y(x(i)))^2} 

Goal: Minimize J(Q0, Q1)

Name: Square Error cost function

This is always gonna to be convex function, hence converge always to global minima 

Typical gradient descent/batch gradient decent take whole training sample to update. sigma[1,m](h(x(i)) - y(i))

