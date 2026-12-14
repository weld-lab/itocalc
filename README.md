# ito

a small maxima package for symbolic stochastic calculus. mostly an excuse to learn ito calculus and maxima at the same time.

for now, the scope is limited to brownian diffusion processes.

## roadmap

### ito calculus

- [x] construction of the ito algebra (`ito_make_algebra`)
- [x] algebraic reduction (`ito_reduce`)
- [x] multidimensional ito's lemma (`ito_diff`)
- [x] multiple independent or correlated brownian motions
- [x] drift extraction (`ito_drift`)
- [x] noise amplitude extraction (`ito_noise_amplitude`)
- [x] infinitesimal quadratic variation (`ito_qvar`)
- [x] infinitesimal quadratic covariation (`ito_qcov`)
- [x] quadratic covariation matrix (`ito_qcov_matrix`)
- [x] diffusion coefficient (`ito_diffusion`)
- [x] diffusion matrix (`ito_diffusion_matrix`)

### expectation and moments

- [ ] expectation of stochastic differentials
- [ ] moment evolution equations
- [ ] variance and covariance evolution equations
- [ ] moment hierarchy
- [ ] moment closure

### generators and evolution equations

- [ ] infinitesimal generator
- [ ] adjoint generator
- [ ] fokker-planck equation
- [ ] backward kolmogorov equation
- [ ] probability current
- [ ] stationary distributions
- [ ] detailed balance

### for later

- [ ] stratonovich calculus
- [ ] ito <-> stratonovich conversion
- [ ] stochastic integrals
- [ ] ito isometry
- [ ] martingales
- [ ] poisson processes and jump processes
- [ ] ito's lemma for jump processes
- [ ] stochastic pdes

### code

- [ ] unit and regression tests
- [ ] argument and correlation matrix validation
- [ ] expression normalization
- [ ] function documentation
- [ ] a few analytical examples

checked items are implemented, but not necessarily fully tested yet.
