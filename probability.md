[back](algebra)  
# Probability space
A probability space (Ω,𝓕(Ω),P) consists of three elements:
1. Ω, the sample space(DE:Menge der Elementarereignisse), the set of all possible outcomes
2. 𝓕(Ω), the event space for all events E (sets of outcomes); 𝓕(Ω)⊆𝓟(Ω) (is a subset of the power set of Ω)
3. P, the probability function, which assigns a probability between 0 and 1 to all events
> Sample events: E={(1,1),(1,2),(2,1),(2,2)} for rolling 2 dice, E=[a,b] for "the measurement is between a and b"  
### 𝓕(Ω) has to fulfill certain conditions:
* ∅∈𝓕(Ω) (the impossible event)
* Ω∈𝓕(Ω) (the certain event)
* ∀A∈𝓕(Ω)∃A′=Ω\A∈𝓕(Ω) (complimentary event)
* the intersection and union of all events is an event  
### P has to fulfill certain conditions:
* P(∅)=0
* P(Ω)=1
* P(A∪B)=P(A)+P(B)-P(A∩B)
## Conditional probability and Independence
Conditional probability P(A|B) (read probability of A given B) = P(A∩B)/P(B)
Events A and B are independent if P(A|B)=P(A) or P(A∩B)=P(A)P(B)