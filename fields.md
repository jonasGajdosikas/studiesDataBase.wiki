[back](algebra)  
# Fields
### What is a field (DE: Körper)
A Field `⟨K,+,⋅⟩` is a set with at least 2 elements `K`, and two binary operations `+` and `⋅`, such that `⟨K,+⟩` and `⟨K\{0},⋅⟩` are commutative groups and has the distributive property:
> `a,b,c∈K:(a+b)c=ac+bc ∧ a(b+c)=ab+ac`
Examples
> Galois field GF(2) with K={0,1} is a field with only two elements

| + | 0 | 1 |   | ⋅ | 0 | 1 |
|---|---|---|---|---|---|---|
| 0 | 0 | 1 |   | 0 | 0 | 0 |
| 1 | 1 | 0 |   | 1 | 0 | 1 |

> Rational numbers `ℚ={ⁿ⁄ₚ|n,p∈ℤ,p≠}`
> Real numbers `ℝ=ℚ∪ Irrational numbers`
> Complex numbers `ℂ`

### Order relations
> for any `x,y∈ℝ:x>y∨x=y∨x<y`
> if `x>y∨x=y:x≥y`; `x<y∨x=y:x≤y`
> Properties:
> * `(x≥y∧x≤y)⇒x=y` (Antisymmetry)
> * `(x≤y∧y≤z)⇒x≤z` (Transitivity)
> *       `x≤y⇒x+z≤y+z` (Compatibility with +)
> * `(x≤y∧z≥0)⇒xz≤yz`
> * `(x≤y∧z≤0)⇒xz≥yz` (Compatibility with ⋅)

## Complex numbers
 In the set `ℂ=ℝ⨯ℝ` we define `(a,b)+(c,d)=(a+c,b+d)` and `(a,b)·(c,d)=(ac−bd,ad+bc)`. then `⟨ℂ,+,⋅⟩` is a field
> `(0,0)` is neutral with `+`; `(1,0)` is with `⋅`  
> the multiplicative inverse of `(a,b)≠(0,0):(a,b)⁻¹=(a/[a²+b²],-b/[a²+b²])`  
> `(a,b)` is usually written as `a+bi` ; `i²=-1`  
The complex numbers can be described by their location in the Gaussian plane (x=real part, y=imaginary part)  
![Complex plane](https://wumbo.net/figure/complex-number/figure-complex-plane-400-250.svg)  

> Trigonometric representation: `r=|α|, φ=arg(α); α=[|α|,arg(α)]=[r,φ]`   
> Multiplication: `α=[|α|,φ]`, `β=[|β|,ψ]`; `α⋅β=[|α|,φ]⋅[|β|,ψ]=[|β|⋅|α|,φ+ψ]`   
> Especially for `αⁿ=[|α|ⁿ,nφ]`, for `n∈ℤ`   
> n-th root: `ωₙ=[ⁿ√(|α|),φ/n+2πk/n],k∈{0,1...n-1}`   
A conjugate complex number to α, ᾱ = a-bi; αᾱ=a²+b²=|α|²  
Triangle inequality `|α|+|β|≥|α+β|`  
