
## Network

From many neurons, different purpose networks can be built.<br>
The brain does not process algebraic calculations directly: additions, multiplication, or any output=f(input).<br>
It solves such problems by applying associations between many neural layers. <br>

A basic network has 3 layers:
- Input
- Hidden
- Output

The hidden layers can learn the hidden invariant regularities of the input.

There can be inhibitory interconnection within each layer.

## Classifier

The network associates different output patterns to different input patterns.

## Auto association

A part of a pattern is detected, then the network completes and recovers the full pattern.
It speeds up the agent, which then shall not re-detect all the details needed for the decision.
In the brain, the Hipocampus, and its CA3 area performs such operation.

Each neuron has a dendrite to each other neuron: FCNN.

## Pattern separation
Pattern auto completion does not work well to patterns with high overlap.
This interference shall be avoided.

**How does Dental Gyrus perform it** <br>
Lot of neurons with lot of inputs and high firing treshold.<br>
It can learn assigning separate neuron to different combinations of the same input.E.g. 
* input:  red, blue, rectangle, circle, 
* output: redRectangle, blueRectangle, redCircle, blueCircle

## Recurency

When neuron A has dendrite to axon of neuron B and B has one to axon of neuron A also, they form recurrenct network.<br>
Without extra input, an initial activation can be maintained for a while.<br>
Re-entrant network therefore can very fast store temporal patterns, without any synapse change.<br>
Recurrency can be 
- Horizontal: among cooperating modules
- Vertical: via the abstraction pipeline

As it can accumulate detectory information from multiple modalities and spots, it is a quick way of storing the current scene without need of learning it.<br>

## Multiple constraint satisfaction

Neurons which are active at once, learn to excite each other, representing a constellation.<br>
Neurons which cannot be active at once, might represent alternatives, and learns to inhibit each other.<br>
When a new detect arrives, one constellation can win and supress the alternative constellations via mutual inhibition.

## Inhibition

The neural networks work in the thin edge between the under- and over-activation.
- Inhibition balances the excitation tzunami
- Most salient pattern matches surpress less salients.
- Enables selecting the most active neurons.

Inhibition types:
- Feedback: inhibits the network in case of high output level.
- Feed forward: prevents over-activation ahead, by monitoring the input.

## Disihibition
It happens when inhibitatory connection inhibits the post synaptic cell, which would inhibit a 3rd cell. <br>
By 1st inhibition the 2nd inhibition weakens, and the 3rd cell remains more active.<br>
BG performs Thalamus activation by disinhibition.

## Abstraction pipeline

Brain modules are connected from direct input toward higher level abstractions.<br>
E.g. the existing visual pipeline: V1, V2, V4, IT , MT modules.

## Convolution neural network

It is a practical abstraction pipeline in artificial neural networks, used even in self-driving cars.<br>
They are mimicking the visual abstraction pipeline.

## Network as Rule processor

It is a practical framework to implement a rule processor with 3 layer neural networks.<br>
It this 3 layers network, there is an Input, Hidden and Output layer.<br>
The synapses of input layer can process reusable pre-calculations among the triggers.<br>
The hidden layer has the triggers, what uses the pre-calculations and encode the IF part of the rules.<br>
The output layer is the pattern generator, the THEN part of the rules.<br>
The output cells have synapses from Hidden layer, and has low threshold. <br>
This way they get activated when any of rule hits in which they are part of the output pattern.<br>

### Predictive coding

- The brain implements hierarchical [Predictive coding](https://en.wikipedia.org/wiki/Predictive_coding).
- Each layer creates competing predictions to its input, then the synapses of the winner prediction is reinforced.
- This way the brain has a working internal model about the world, and can predict the next state.
- This prediction is needed as a preparatory set for the agent's movement muscles.
- It has to jump not where the prey is, but where it will be.

### Episodes, Objects, Places and Map

- In a predictive hierarchy, there is an Input layer, an Output layer, and many Hidden layers in between.
- The input is an Episode
- The hidden layers encode common factors between the episodes, such as repeating Objects and Places.
- The movement between the Places defines a repeatedly experienced graph which is the world Map.
