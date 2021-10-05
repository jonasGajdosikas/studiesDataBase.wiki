[back](math_extra)
# Metric Spaces
## Week 1
### What is a metric?
A metric Space is a space (e.g. ℝ²) with a way to measure the distance between two points (usually P and Q).  
In Euclidean space distance is given by `√((xp-xq)²+(yp-yq)²)`  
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
## Week 2
### What is the length of a path?  
The length of a path is the curve integral for said path between P and Q  
It is approximated by the sum `d(P,P1)+d(P1,P2)...d(Pn,Q)` with n intermediary points as n goes to infinity  
### π in different metrics
π in a metric is the length of B((0,0),1)
## Week 3
### Distance in 3 dimensions
It is calculated the same way, but there is a third coordinate:
> `√((xp-xq)²+(yp-yq)²+(zp-zq)²)`  
### Arc length distance  
The distance of two points on a sphere can be assigned to be the length of shortest arc connecting them.  

