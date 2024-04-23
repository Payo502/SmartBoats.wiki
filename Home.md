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
The purpose of the experiment is not just to find which utility function maximizes point collection but to deeply understand how these functions dictate the agents' behavior patterns. Do they become more cautious, aggressive, or strategic? How does the change from a linear to a non-linear utility function alter their priorities within the game?

It's hypothesized that non-linear utility functions will lead to more nuanced behaviors, reflecting a greater or lesser aversion to risk based on the increased or decreased emphasis on distance.

## Results
The first thing I needed to do was to set up a way to be able to collect data from each boat as I run the simulation. So i modified the existing Smart Boats project and added methods to collect data ath the end of each generation. However, I was only interested in collecting the data of the best "Pirate Boat" and "Normal Boat" of each generation. I then added a way to export this data to an .csv file because I was planning on using Pandas in python to process all the data. Git Repo: [Data Analysis](https://github.com/Payo502/data_Analysis_Smart_Boats.git)

When I was testing I would run the simulation for a couple of generations and then open the csv file it created and compare all the stats with the ones on the saved prefabs, to ensure that I was colling the right data at the right time. 

On the surface level I was testing, what utility function would work the best to allow the "Pirate Boats" and "Normal Boats" to gain the most points, but on a deeper level I was more interested in figuring out what characteristic of the agents contributed the most to the success of the agents. And expore how this changes by changing the utility function used by the agents. 

### Initial Results
The first comparison is between each of the utility functions in comparison to the original linear utility function. I compared them over 300 generations, and calculated the avarage points gained for every 5 generations, since the variation from generation to generation was very minimal. Separating them would give me a much clearer idea of how the simulation is developing. 
I also looked at the effects of changing utiliti functions for both the "Pirate Boats" and the "Normal Boats".


## Big-O Notation

## Regression Model
