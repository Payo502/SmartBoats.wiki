# Comparing Different Utility Functions

***

## Description
## Justification
## Research
The current utility calculation linearly maps the distance to a utility value. Something that could make things interesting is to experiment with non-linear mappings, such as exponential, logarithmic, or quadratic functions, which can emphasize or de-emphasize the effects of distance on the agents.
### Quadratic Utility Function
This function could be used to penalize distance harsher than a linear relationship would allow. This function squares the distance, therefore, accelerating the rate of utility loss with distance.
### Formula

𝑈(𝑑,𝑡) = 𝑊𝑡 ⋅ (1 − 𝑑 / 𝑆)^2)

The quadratic term represents the penalty for distance, and ‘S’ normalizes the distance. 

The object’s ‘Wt’ is used to multiply the resulting utility to give the appropriate scale.

### Code
`var distanceNormalized = (raycastHit.distance / (sight * sightFactor));`

`var distanceIndex = 1.0f - Mathf.Pow(distanceNormalized, 2);`

### Exponential Utility Function
This function is based on a rapid decrease initially that slows down as the distance increases. The utility decreases exponentially based on the distance. A slight increase in distance significantly reduces the utility, but this reduction becomes less dramatic as distance increases. 
### Formula
𝑈(𝑑,𝑡) = 𝑊𝑡 ⋅ 𝑒^−𝜆⋅𝑑

Wt – Is the weight of the object of type ‘t.’ 

The exponential part decreases the utility as the distance increases, and this is multiplied by the objects' weight to reflect its importance.

 This form is particularly useful for modeling situations where the utility of a given action or resource decreases exponentially with distance or another factor. It can model scenarios where closer targets are significantly more valuable than distant ones, which might be realistic in settings where proximity is very important.

### Code
`var distanceNormalized = (raycastHit.distance / (sight * sightFactor));`

`float decayrate = 0.5f;`

`var distanceIndex = 1.0f - Mathf.Exp(-distanceNormalized * decayrate);`

### Logarithmic Utility Function
A logarithmic function increases quickly at first but slows down as the input grows, which is the opposite of exponential decay. This is often used to model phenomena where the effect of the input decreases as the input increases.

### Formula
U(d,t) = Wt ⋅ (a−b⋅log(d+1))

Wt - scales the utility up or down based on the object's importance.

a,b - Define the utility scaling and decay rate

The logarithmic utility function is great for scenarios where the initial increments of a resource or action are highly valuable, but each additional increment offers a diminishing return. This can simulate resource collection scenarios where the urgency or value decreases as the agent's capacity or saturation increases.

### Code
`var distanceNormalized = (raycastHit.distance / (sight * sightFactor));`

`float scaleParameter = 5f;`

`var distanceIndex = 1.0f - Mathf.Log(1 + distanceNormalized * scaleParameter);`

## Big-O Notation

## Regression Model
