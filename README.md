# Nonmonotonicity of the shifted beta probabilities

[Original question / 原题](https://doi.org/10.3390/e26110938)

Let I_x(α,β) be the regularized incomplete beta function and set

    p(α,β,u)=I_((α−u)/(α+β−u))(α,β),     α>max(u,0).

For each fixed β>0 and 0<u<1/2, this function of α is neither increasing nor decreasing. In particular the numerical decreasing-range proposal at the end of §2 of Kurt Hornik's 2024 article fails throughout 0<u≤1/3, including for every β>1 specified there. The article's proved cases u=0 and u=1 stand. [Hornik, §2](https://doi.org/10.3390/e26110938)

## A two-point counterexample

For β=2 the CDF is x^α(1+α(1−x)). At u=1/3, the values for α=1/2 and α=1 are respectively 19/(13√13) and 7/16. The latter is strictly larger, since 304²<91²·13. More generally, for u>0 the probability tends to zero as α↓u and is positive throughout its domain. For example, near u one can bound the integral up to x by a constant times x^(u/2), since x tends to zero, α stays above u/2, and the beta normalizing constant is continuous and positive there. This alone excludes global decrease.

## Approach to the limit from above

Write f(y)=y^(β−1)e^(−y)/Γ(β), the unit-rate gamma density, and Q(β)=∫_β^∞ f(y)dy. For fixed β>0 and fixed u,

    p(α,β,u)=Q(β)+β f(β)(1/2−u)/α+O(α⁻²).

To prove this, if X has the Beta(α,β) distribution, the variable Y=α(1−X) has density

    f(y) [Γ(α+β)/(Γ(α) α^β)] · exp(y) (1−y/α)^(α−1),      0<y<α.

The standard Stirling expansion for the gamma ratio gives 1+β(β−1)/(2α)+O(α⁻²) for the bracket. Taylor expansion of the last factor, uniformly on any fixed bounded interval of nonnegative y, gives 1+(y−y²/2)/α+O(α⁻²). The event defining p is Y≥a with a=αβ/(α+β−u)=β+β(u−β)/α+O(α⁻²). It suffices to integrate the lower tail up to a, so the uniform expansion on a bounded interval suffices even for 0<β<1, since f is integrable there. Its first correction uses

    ∫₀^β f(y)[β(β−1)/2+y−y²/2]dy = β f(β)(2β−1)/2.

Indeed the integrand is the derivative of y f(y)(β−1+y)/2, whose value at zero tends to zero. Accounting also for the shift from β to a, and subtracting the lower tail from one, yields the stated expansion. For u<1/2 the coefficient is positive. The function therefore takes values strictly larger than its limiting value at infinity, which excludes global increase. Combined with the lower endpoint, this proves the assertion. AI-assisted proof for independent review.
