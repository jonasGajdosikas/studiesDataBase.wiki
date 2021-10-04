# Metric Spaces
## Week 1
### What is a metric?
A metric Space is a space (e.g. ℝ²) with a way to measure the distance between two points (usually P and Q).  
In Euclidean space distance is given by `√((xₚ-xq)²+(yₚ-yq)²)`  
More specifically, it is a way to assign a value (distance) for any pair of two points, that satisfies following conditions:
* all distances are non-negative
* it is symmetric `(d(P,Q)==d(Q,P))`
* for any two points, the distance is zero if, and only if, both points coincide
* it satisfies the triangle inequality `d(P,Q)≤d(P,R)+d(R,Q)`
> Notation  
> * d(P,Q) - distance between points P and Q
> * B((x,y),r) - a ball around the point (x,y) with the radius r  
### Taxi metric  
In taxi metric distance is defined as `d(p,q)=|x.p-x.q|+|y.p-y.q|`  
> generalized metric `dₙ(P,Q)=ⁿ√(|x.p-x.q|ⁿ+|y.p-y.q|ⁿ)`, for 1≤n<+∞  
### French railroad metric  
d.railroad(P,Q)=d(P,O)+d(O,Q), where O is the origin

