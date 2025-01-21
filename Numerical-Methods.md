This is the section that provides an overview of the numerical methods used in this project.

# Integrators

To solve the differential equation of motion for the moving body, we use numerical integrators as their are no closed form solutions for the rotational and translational movements of satellites and celestial bodies. Therefore, to perform the integrations the following options are provided.

## Runge-Kutta-Fehlberg (RK45)

This method finds the error between taking a fourth order step and a fifth order step with errors on the order of $O(h^4)$ and $O(h^5)$ respectively and determines the best step size to keep the fourth order step's error within the desired bounds. The runge-kutta coefficients used in this implementation are defined as:

| k        | A(k)    | B(K,L)   |          |          |         |          | C(k)    | C(k)    | C(k)    |
| -------- | ------- | -------- | -------- | -------- | ------- | -------- | ------- | ------- | ------- |
| 1        | 0       |          |          |          |         |          | 1/9     | 41/450  | 1/150   |
| 2        | 2/9     | 2/9      |          |          |         |          | 0       | 0       | 0       |
| 3        | 1/3     | 1/12     | 1/4      |          |         |          | 9/20    | 12/25   | -3/100  |
| 4        | 3/4     | 69/128   | -243/128 | 135/64   |         |          | 16/45   | 32/225  | 16/75   |
| 5        | 1       | -17/12   | 27/4     | -27/5    | 16/15   |          | 1/12    | 1/30    | 1/20    |
| 6        | 5/6     | 65/432   | -5/16    | 13/16    | 4/27    | 5/144    |         | 6/25    | -6/25   |

