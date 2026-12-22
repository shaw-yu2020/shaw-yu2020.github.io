---
title: Toml Reference
weight: 2
---

## Residual Helmholtz Terms

### Polynomial Term

```katex
\alpha^r=\sum_i{n_i\tau^{t_i}\delta^{di}}
```

```katex
\left(\frac{\partial\alpha^r}{\partial\delta}\right)
=\sum_i{{n_i}{d_i}\tau^{t_i}\delta^{di-1}}
```

```katex
\left(\frac{\partial^2\alpha^r}{\partial\delta^2}\right)
=\sum_i{{n_i}{d_i}\left(d_i-1\right)\tau^{t_i}\delta^{di-2}}
```

### Exponential Term

```katex
\alpha^r=\sum_i{n_i\tau^{t_i}\delta^{di}\exp\left(-\delta^{l_i}\right)}
```

```katex
\left(\frac{\partial\alpha^r}{\partial\delta}\right)
=\sum_i
n_i\tau^{t_i}
\left(d_i\delta^{di-1}-l_i\delta^{l_i-1}\delta^{d_i}\right)
\exp\left(-\delta^{l_i}\right)
```

## Ancillary Equations

```katex
\theta=1-\frac{T}{T_c}
```

### Vapor Pressure Equations

eq=1

```katex
\ln\left(\frac{p_s}{p_c}\right)
=\frac{T_c}{T}\sum_i{n_i\theta^{t_i}}
```

### Saturated Vapor Density Equations

eq=1

```katex
\ln\left(\frac{\rho_{vap}}{\rho_c}\right)
=\sum_i{n_i\theta^{t_i}}
```

### Saturated Liquid Density Equations

eq=1

```katex
\frac{\rho_{liq}}{\rho_c}
=1+\sum_i{n_i\theta^{t_i}}
```
