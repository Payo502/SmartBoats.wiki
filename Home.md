# Comparing Different Utility Functions

***

## Project Overview
This project focuses on an intriguing aspect of artificial intelligence within game environments: how different utility functions influence the behavior of autonomous agents. Set in a simulated marine world, the agents—small boats and pirates—navigate a dynamic playing field dotted with yellow boxes. These boxes are the game's currency, points for the small boats and a dual opportunity for points and predation for the pirate boats.

## Core of the Simulation
Agents interact with their world through a system akin to echolocation, using "rays of sight" to sense their surroundings. These rays extend around the agents, scanning for objects within a set range, known as Sight. Each detected object assigns a utility value to the direction it's found in, guiding the agents towards the highest utility path—a calculated decision based on the potential payoff of their actions.

## Examining Utility Functions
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

## Purpose and Hypothesis
The expectation is that these behaviors will manifest as a significant shift in how agents assess the value of immediate versus distant rewards. 
The overarching goal is not only to identify the most efficient utility function in terms of point accumulation but also to discover the mechanics that result in the highest levels of performance and adaptability in agent behavior.


## Big-O Notation
This section presents a Big O complexity analysis of the quadratic, exponential and logarithmic utility functions used in the simulation.

The quadratic utility function includes basic arithmetic operations and a single squaring operation. These are time-constant operations, resulting in O(1) complexity for a single operation.
The overall impact: Since each agent performs this calculation independently and only once per decision making step, the overall complexity for an "n" amount of agents remains linear, O(n).

The exponential utility function involves a series expansion, which can be considered O(1) due to the fixed number of elements calculated.
The overall impact: Similar to the quadratic function, the exponential utility calcualted for "n" number of agents will result in O(n).

The logarithmic computation is generally more complex than a linear arithmetic, but its still considered constant-time.
The overall impact: For "n" agents the complexity is again O(n).

While the individual complexity of the utility functions is O(1), the overall impact on the simulation is of O(n) complexity, proportional to the number of agents. However, its important to take into account that while they are all O(1), you have to look at the hidden constants as complex operations like exponential and logarithmic can be more computationally taxing. 

## Initial Results

Focusing on normal boats was more insightful for the study since they showed greater changes in behavior when different utility functions were applied. Pirates had a simpler goal, which didn't vary as much, but the normal boats had to balance risk and reward more delicately, giving us clearer data on how utility functions affect agent decisions.

![NormalBoatsLogarithmicGvP](https://github.com/Payo502/SmartBoats/assets/125614031/bf7b18e1-a50d-49bf-9d5f-da145832ce91)
The bar graph shows variability in the average points per generation, suggesting that the logarithmic function may provide a strong early advantage, potentially due to its initial high utility for closer targets. However, it seems to lose consistency over time.

To investigate this behahviour further I will conduct a detailed analysis of the moving speed and sight over generations, potentially using line plots, to understand if the agents optimize their movement and sight parameters to take advantage of this logarithmic utility.



![NormalBoatsExponentialGvP](https://github.com/Payo502/SmartBoats/assets/125614031/b3defbe5-05f6-4611-91ad-cfff43abfeb7)
The exponential function appears to lead to an overall higher point accumulation compared to the linear function. This might suggest that the steeper decrease in utility value makes closer targets much more appealing, encouraging a focused collection strategy.

I believe that to get more information on what attribute (moving speed, sight) directly contributes to the higher accumulation of points, I will conduct a regression analysis to find out exactly what attributes lead to the higher point count.

![NormalBoatsQuadraticGvP](https://github.com/Payo502/SmartBoats/assets/125614031/fbba08f1-b2dc-44d6-be5d-8e1d9899a40b)
Fluctuations in the performance of the quadratic function may indicate a balanced strategy where boats weigh the costs and benefits of distant versus close targets more dynamically.

I plan to utilize residual plots from the regression analysis, as they offer a clear visual representation of prediction discrepancies. This will allow me to pinpoint the accuracy of different utility functions in forecasting the agents' successful behaviors and refine our understanding of their decision-making processes.



## Regression Model

