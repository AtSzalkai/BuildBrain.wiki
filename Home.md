Welcome to the BuildBrain wiki!
This is a wiki book about Building a Brain

## Functional model
Functional model does almost the same job as the original system, but
- on different substrate
- different way
The procedural computer is more effective when calulating in its own way.
However, we try to keep each benifit of neural network's way of representing and counting.

Such functional brain models:
Act-R
Numenta

## Network

### Auto association
A part of a pattern is detected, then the network completes the full pattern.
It speeds up the agent, which then shall not re-detect all the details needed for the decision.

Each neuron has a dendrite to each other neuron: FCNN.


### 6 Princliples by R. O'Reiley

1. Biological realism
1. Distributed representation
1. Inhibitory competition
1. Bidirectiaonal activation
1. Hebb learning
1. Reward based learning

## Pattern separation
Pattern auto completion does not work well to patterns with high overlap.
This interference shall be avoided.

**How does Dental Gyrrus perform it** <br>
Lot of neurons with lot of inputs and high firing treshold.<br>
It can learn assigning separate neuron to different combinations of the same input.E.g. 
* input:  red, blue, rectangle, circle, 
* output: redRectangle, blueRectangle, redCircle, blueCircle

## Recurrency

Recurrency maintains information in a recurrent network.<br>
It is useful for multiple constraint satisfaction also.

### Inhibition

Most salient pattern matches surpress less salients.
Win top N
- Feedback inhibit by output level
- Feedfwd inhibit to keep cool.

### Disihibition
Eg. BG activates by inhibition of inhibition.

### Convolutional neural network

### Brain modules and abstraction
E.g. V1,V2,V4,IT,MT