
### Auto association
A part of a pattern is detected, then the network completes the full pattern.
It speeds up the agent, which then shall not re-detect all the details needed for the decision.

Each neuron has a dendrite to each other neuron: FCNN.



## Pattern separation
Pattern auto completion does not work well to patterns with high overlap.
This interference shall be avoided.

**How does Dental Gyrrus perform it** <br>
Lot of neurons with lot of inputs and high firing treshold.<br>
It can learn assigning separate neuron to different combinations of the same input.E.g. 
* input:  red, blue, rectangle, circle, 
* output: redRectangle, blueRectangle, redCircle, blueCircle

## Recurrency

### Memory
One benefit of recurrent connections in neural network is to maintain information.<br>
It is a quick way of learning without synaps change.<br>

### Multiple constraint satisfaction
Neurons which are 
- active at once, learn to excite each other,
- not active at once, inhibit each other


## Inhibition
Inhibition has a lot of functions in the Brain
- It balances the excitation tzunami
- Most salient pattern matches surpress less salients.
- Win top N
> Feedback inhibit by output level
> Feedfwd inhibit to keep cool.

## Disihibition
It happens when inhibitatory connection inhibits the post synaptic cell, which would inhibit a 3rd cell. <br>
By 1st inhibition the 2nd inhibition weakens, and the 3rd cell remains more active.<br>
BG performs Thalamus activation by disinhibition.

## Convolutional neural network

## Brain modules and abstraction
E.g. V1,V2,V4,IT,MT