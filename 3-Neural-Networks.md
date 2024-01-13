
## Neural network (NN)

A NN is a set of neurons connected to each other. From many neurons, different purpose networks can build up.<br>
The NN associates from input patterns to output patterns.
The brain does not process algebraic calculations directly: additions, multiplication, or any output=f(input).<br>
It solves such problems by applying associations between many neural layers. <br>

A basic network has 3 layers:
- Input
- Hidden
- Output

The hidden layers can learn the hidden invariant regularities of the input.
There can be inhibitory interconnection within each layer.

## Types of networks

### Classifier NN

The NN associates from input pattern in order to classify the input into categories.<br> 
E.g. this is a dog, a cat, a fork, a stone.
Later layers can decide what to do with that info.

### Recurent NN

When neuron A has dendrite to axon of neuron B and B has one to axon of neuron A also, they form recurrenct network.<br>
Without extra input, an initial activation can be maintained for a while.<br>
Re-entrant network therefore can very fast store temporal patterns, without any synapse change.<br>
Recurrency can be 
- Horizontal: among cooperating modules
- Vertical: via the abstraction pipeline

As it can accumulate detectory information from multiple modalities and spots, it is a quick way of storing the current scene without need of learning it.<br>

### Auto associator NN
A part of a pattern is detected, then the network completes and recovers the full pattern.<br>
It speeds up the agent, which then shall not re-detect all the details needed for the decision.<br>
In the brain, the Hipocampus, and its CA3 area performs such operation.<br>
Each neuron has a dendrite to each other neuron in a Fully connected NN (FCNN).

### Convolutional NN

In CNN, multiple feature detectors are repeated in more dimensions to the input.
More layers of such detectors enable higher level interpretation, such as image recognition.
There are more kinds of layers:
|Type|Function|
|--|--|
|Convolution|Feature detector such / - O shapes|
|Pool|Summarizes the result of close (e.g. 2x2) convolution blocks|
|Fully connected|Classic network with connection from each input to each output cells|

See [Wiki](https://en.wikipedia.org/wiki/Convolutional_neural_network)

## Network processes

### Pattern separation
Pattern auto completion does not work well to patterns with high overlap.
This interference shall be avoided.

**How does Dental Gyrus perform it** <br>
Lot of neurons with lot of inputs and high firing treshold.<br>
It can learn assigning separate neuron to different combinations of the same input.E.g. 
* input:  red, blue, rectangle, circle, 
* output: redRectangle, blueRectangle, redCircle, blueCircle

### Multiple constraint satisfaction
Neurons which are active at once, learn to excite each other, representing a constellation.<br>
Neurons which cannot be active at once, might represent alternatives, and learns to inhibit each other.<br>
When a new detect arrives, one constellation can win and supress the alternative constellations via mutual inhibition.

### Disihibition
It is inhibition of inhibition. An inhibitor connection inhibits the post synaptic cell, which would inhibit a 3rd cell.
By 1st inhibition the 2nd inhibition weakens, and the 3rd cell remains more active.<br>
Like neuron A's inhibitor neuron B is inhibited by neuron C, the B cannot inhibit A, which does not surpress neuron A's activation.<br>
For example in Basal Ganglia the Thalamus activation is controlled by disinhibition.<br>

### Abstraction pipeline
Brain modules are connected from direct input toward higher level abstractions.<br>
E.g. the existing visual pipeline: V1, V2, V4, IT , MT modules.

### Convolution neural network
It is a practical abstraction pipeline in artificial neural networks, used even in self-driving cars.<br>
They are mimicking the visual abstraction pipeline.

## Synchron in networks

The syncronous cooperation enables neurons to fire at once, achieve target activation, and helps learning.
There are some known brain timer signal frequences.
[Neural_oscillation](https://en.wikipedia.org/wiki/Neural_oscillation)
|Name|Function|Hz|Amplitude|
|--|--|--|--|
|Gamma|Stress|30-40|smaller|
|Beta|Alert, working|13-30|small|
|Alpha|Relax, eyes closed|8-12|low|
|Theta|Free flow|4-7|high|
|Delta|Sleep|0.1-3|highest|


## Learning in networks

### Competitive learning: existing constellations in the world
Competitive learning is 
- _Unsupervised_ learning: no error signal.
- Combination of Hebbian learning and inhibition. 

With the example of a network learning different shapes:
- Initially, each neuron has a random set of synapses to the input space.
- When detecting a shape, some neurons are more active then the others.
- Via lateral inhibitory connections, these neurons suppress the less active ones. 
- The set of remaining active neurons is a population code. 
- This active set represents the current shape toward the system.
- The learning performs adjustment of the detector synapses of the most active detector toward this current shape.

See [Wiki](https://en.wikipedia.org/wiki/Competitive_learning)

### Error-driven learning: constellations relevant for action selection
Hebbian learning is less powerful than learning method that gain from error signals.<br>
Also, there are a lot of differences in the world which is not relevant to action selection. The agent doesn't need to learn all.
- It is a _supervised_ learning, given a right output to compare the actual output with.
- Neural networks predict outcome of inference.
- Then real outcome is detected and error is calculated between the expected and detected pattern.
- The synapse strengths are updated proportional to the error level.

See [Wiki](https://en.wikipedia.org/wiki/Error-driven_learning)

### Reinforcement learning
- It narrows the learning to action relevancy of input patterns.
- The agent has action result predicting associator network modules.
- The agent select the action with best associated result.
- The agent performs that action.
- The outcome is measured, and compared to the prediction.
- The difference of prediction from the action outcome is the surprise, or prediction error.
- The winning action module will learn by changing weights in order to decrease next prediction errors.
- This saves energy for the agent, and gives evolutionary advantage for survival.

In animals
- The dopamine level is proportional to the surprise.
- The dopamine sensitive synapses change their weights. 

### Learning formulas

x: pre-synaptic activation<br>
y: post-synaptic activation.<br>
w: weight (or strength) of the synapse. <br>
dw: chane of w (synapse strength). <br>
e is the learning speed mutliplier, less than 1.<br>

- Hebbian learning: dw = e*y*(x-w) <br>
- Constrastive version is the delta rule: dw = (x'y' - xy)e <br> 
  x' and y': experienced, while x and y are the expected activations.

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
