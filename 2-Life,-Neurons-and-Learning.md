## Life

- The physical laws cause molecule movement, collision, reactions and reconfiguration. 
- If the matter has a special constellation with a boundary, these laws cause the structure to perform self-correction and replication.<br>
- The boundary between the system and its environment acts as a [Markov-blanket](https://en.wikipedia.org/wiki/Markov_blanket) enabling inward information and outward actions.
- Therefor the system has a subjective point of view. It answers the challenges of the environment. More complex systems model more details of the environment and predict the changes. <br>
- The internal processing and outward actions require energy. There are 2 types of energy: heat and usable free energy. The free energy can be used for the actions.

![](https://github.com/AtSzalkai/BuildBrain/blob/main/bacterial.jpg)

## Quorum sensing: Origin of Neurons
It is an ancient process: the bacteria cell produces marker molecule M. <br>
If it detects much more molecule M than it produced, then it knows that it is in a great population of its kind.<br>
In such cases the members of this population starts producing molecule P which can be e.g. a film, an digesting fluid, etc. <br>

In [neurons](https://en.wikipedia.org/wiki/Neuron) this effect has advanced to support computations:
- The molecule M and P can be the same. If enough dendrite reports M, then the axon produces M. 
- Grew axons, dendrites and connecting synapses. This way the transmitter only effects connected neurons, building a computation network.<br>

Neurons can detect different [Hormons](https://en.wikipedia.org/wiki/Hormone) like 
- Serotonin: it signals achieved goal
- Dopamin: it signals good step toward a goal

## Neural Operation
- Cell body and axon base has a resting potential (-70 mV.)
- Dendrite tree collects trigger signals from other neurons to the axon base.
- Axon base bursts if its activation potential reached.(+40 mV) 
- Axon body publish the burst along.
- More axons together encode an output vector, which is a transformation of the original input vector.

## Excitation
- Excitatory synapses uses Glutamate or similar neuro-transmitters to help the post synaptic cell body to exceed the treshold.

## Inhibition

The neural networks work in the thin edge between the under- and over-activation.
- Inhibition balances the excitation tzunami
- Most salient pattern matches surpress less salients.
- Enables selecting the most active neurons.

Inhibition types:
- Feedback: inhibits the network in case of high output level.
- Feed forward: prevents over-activation ahead, by monitoring the input.

- Excitatory synapses uses GABA or similar neuro-transmitters to decrease the post synaptic cell soma potential.

## Dendrite types
There are differences between 2 kind of dendrites:
- Distal, or context dendrites are far from the the cell body, and help just preparing for the burst.
- Basal, or direct dendrites are near to cell body, and can cause burst.
If distal dendrites prepared the cell for bursting, then for the direct input the cell can bursts sooner than the others, and inhibit the other cells.

## Neuron types
Different neuron types have different processing specifics. From this long list you can see how many different types of neurons the nature found useful.

|  |  |
|--|--|
|Pyramid|Has long and strong axon to send signals far|
|Stellar|Local quick cheap processing|
|Glial|Supporting neuron stability|
|Basket|Interneurons that form a dense plexus of terminals around the soma of target cells, found in the cortex and cerebellum
|Betz|Large motor neurons|
|Lugaro|Interneurons of the cerebellum|
|Medium spiny|Most neurons in the corpus striatum|
|Purkinje|Huge neurons in the cerebellum, a type of Golgi I multipolar neuron|
|Renshaw|With both ends linked to alpha motor neurons|
|Unipolar brush|Interneurons with unique dendrite ending in a brush-like tuft|
|Granule|A type of Golgi II neuron|
|Anterior horn|Motoneurons located in the spinal cord|
|Spindle|Interneurons that connect widely separated areas of the brain. Large cell, long range communication in large brains, fast information processing and transfer along highly specific projections, evolved in relation to emerging social behaviors|

## Calculation in dendrites
- Dendrites connect to axons or dendrites of other neurons via synapses, and collect the activation states.
- Dendrite can form a tree which have branches. The junctions can perform AND or OR operations on the input signals.
- One synapse can join specially to another synapse, and modulate transmission of that synapse.

## Pattern detection 
- Many neurons share a common input space.<br>
- A pattern presents on this input space.<br>
- Each neuron triggers to different input pattern.<br>
- The neuron output is proportional to the resemblance of the current pattern to its trigger pattern.
- The top N active neurons represent the pattern for higher levels.

## Learning

- The pre-synaptic neuron's axon connects at a synapse to an axon of the post-synapctic neuron.<br>
- The strength of the synapse can change, it is the learning. 
- The change can depending on activation of the pre-synaptic neuron's axon (x) and the activation post-synaptic neuron (y).

### Hebbian learning: the fundamental process
It is needed to learn the static structure of the world irrelevant to actions.<br>
Cooperation of neurons lead to learning by Hebbian 'fire together wire together' rule <br> 
Its further depends on timing. 
If a pre-synaptic cell is a active a bit ahead of the post synaptic one, then the synapse strengthens.

### Competitive learning: existing constellations in the world
Competitive learning is combination of Hebbian learning and inhibition. E.g. a network learns different shapes.<br>
- Initially, each neuron has a random set of synapses to the input space.
- When detecting a shape, some neurons are more active then the others.
- Via lateral inhibitory connections, these neurons suppress the less active ones. The set of remaining active neurons is a population code. This active set represents the current shape. 
- The learning performs adjustment of the detector synapses of the most active detector toward this current shape.

### Error-driven learning: constellations relevant for action selection
There are a lot of differences in the world which is not relevant to action selection. The agent doesn't need to learn all.
This method narrows the learning to action relevancy of input patterns.<br>
- Neural networks predict outcome of inference.
- Then real outcome is detected and error is calculated between the expected and detected pattern.
- The synapse strengths are updated proportional to the error level.

### Reinforcement learning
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


### Unified learning formula
The refined version is the delta rule: dw = (x'y' - xy)e   
Here x' and y' are the experienced, while x and y are the expected activation pre and post synaptic activations, e is the learning speed.
