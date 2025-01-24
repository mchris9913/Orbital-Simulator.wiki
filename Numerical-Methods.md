This is the section that provides an overview of the numerical methods used in this project.

# Integrators

To solve the differential equation of motion for the moving body, we use numerical integrators as their are no closed form solutions for the rotational and translational movements of satellites and celestial bodies. Therefore, to perform the integrations the following options are provided.

## Runge-Kutta-Fehlberg (RK45)

This method finds the error between taking a fourth order step and a fifth order step with errors on the order of $O(h^4)$ and $O(h^5)$ respectively and determines the best step size to keep the fourth order step's error within the desired bounds. The runge-kutta coefficients used in this implementation are defined as:

| K        | A(K)    | B(K,L)   |          |          |         |          | C(K)    | CH(K)   | CT(K)   |
| -------- | ------- | -------- | -------- | -------- | ------- | -------- | ------- | ------- | ------- |
| 1        | 0       |          |          |          |         |          | 1/9     | 41/450  | 1/150   |
| 2        | 2/9     | 2/9      |          |          |         |          | 0       | 0       | 0       |
| 3        | 1/3     | 1/12     | 1/4      |          |         |          | 9/20    | 12/25   | -3/100  |
| 4        | 3/4     | 69/128   | -243/128 | 135/64   |         |          | 16/45   | 32/225  | 16/75   |
| 5        | 1       | -17/12   | 27/4     | -27/5    | 16/15   |          | 1/12    | 1/30    | 1/20    |
| 6        | 5/6     | 65/432   | -5/16    | 13/16    | 4/27    | 5/144    |         | 6/25    | -6/25   |

Where we solve our differential equation $\dot{x} = f(t,x)$ using six different increments:

```math
\begin{aligned}
k_1 & = h * f(t + A(1)*h, x) \\
k_2 & = h * f(t + A(2)*h, x + B(2,1) * k_1) \\
k_3 & = h * f(t + A(3)*h, x + B(3,1) * k_1 + B(3,2) * k_2) \\
k_4 & = h * f(t + A(4)*h, x + B(4,1) * k_1 + B(4,2) * k_2 + B(4,3) * k_3) \\
k_5 & = h * f(t + A(5)*h, x + B(5,1) * k_1 + B(5,2) * k_2 + B(5,3) * k_3 + B(5,4) * k_4) \\
k_6 & = h * f(t + A(6)*h, x + B(6,1) * k_1 + B(6,2) * k_2 + B(6,3) * k_3 + B(6,4) * k_4 + B(6,5) * k_5) \\
x(t + h) & = x(t) + CH(1) * k_1 + CH(2) * k_2 + CH(3) * k_3 + CH(4) * k_4 + CH(5) * k_5 + CH(6) * k_6 \\
\end{aligned}
```

where $h$ is the desired step size. This method applies an adaptive step size where we reset the step every step to a predefined value and shrink it until the step size meets the desired error tolerance. We can define the error tolerance and the adaptive step as:

```math
\begin{aligned}
err & = \left| CT(1) * k_1 + CT(2) * k_2 + CT(3) * k_3 + CT(4) * k_4 + CT(5) * k_5 + CT(6) * k_6 \right| \\
h_{i+1} & = 0.9 * h_i * \left(\frac{\epsilon}{err}\right) \\ 
\end{aligned}
```

# Interpolators

To solve the desired differential equations at specific timestamps, while keeping a high execution speed we can interpolate between the adaptive step size points. To perform the interpolation, the following options are provided.

## Cubic Spline Interpolation


