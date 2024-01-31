## Brain locations of Psychological functions 

- Sensory processing and semantic knowledge is stored in PC (posterior cortex)
- Episodic memory is in HC (hippocampus)
- Working memory and executive function is in the FC (frontal cortex) and BG (basal ganglia)
- Reward processing and motivational systems (from the medial frontal cortex down to the brain stem)

## Brain Waves
Brain uses different frequencies for specific tasks. Higher frequencies for module local calculations, and slower ones in communication between remote modules.

|Wave|Hz|Function|
|--|--|--|
|Delta|1|Slow wave sleep|
|Theta|5|Learning, memory, spatial navigation|
|Alpha|10|Network coordination and communication. Dominates modules not in use|
|Beta|15|Active concentration|
|Gamma|40|Working Memory, Attention|

## Module specific representation

Based on [publications of Randall C. O'Reiley](https://www.colorado.edu/faculty/oreilly/publications)
Different brain modules uses different representations.<br>
PC and FC uses the same Cortical Column - Thalamic loop.<br>

|Organ|Represent|
|--|--|
|Pariteal Cortex(PC)|Semantic knowledge accumulated over time overlapping, distributed, embedded in modality spec areas|
|Hippocampus(HC)|Distributed, sparse, separated, 1 unit active at a time: the conjunction of all active features|
|Frontal Cortex(FC)|Uses isolated, combinational representation.<br> Each feature is separate active unit.<br> The recurrent connection it maintain the data|

## Bayesian Inference

The detection system is noisy and ambivalent. The agent must find out what is the most probable cause of its detection.<br>
Bayesian Theory helps selecting which event H is the most probable cause of the detect D.
* P(H) means probability of event H.
* P(H|D) connects 2 events: it means conditional probability of event H, given event D is sure.<br> Here, it is also the Posterior probability of H hypothesis given the data D: if D sure how sure is H. 
* P(D|H) is the Likelihood: probability of Data given Hypothesis: H happened, how surely D is detected.
* P(H|D) = P(D|H)*P(H)/P(D) is the formula if we know how surely H causes D; then detecting D how sure was H the cause. 
* This way, after detecting D, an algorithm can loop through H external events, and find the most probable one.

## The inside-out approach

Brain calculations are based on actions and the detected results of these actions, as proposed by the [book of Buzsaki](https://www.amazon.com/Brain-Inside-Out-Gy-C3-B6rgy-Buzs-C3-A1ki-ebook-dp-B07QMY6MQ9/dp/B07QMY6MQ9/ref=mt_other?_encoding=UTF8&me=&qid=).
The earliest task in evolution history of neurons was to initiate movements, by activating the muscles.
In more advanced agents, the movement is improved by sensory data. But the detection plays only secondary role.
This conclusion is supported by the fact, that in the sensory stream there are twice as many axons from the higher abstract layers downward to sensors, than from bottom up from the sensors to the higher abstract areas.
This means that the brain 
* predict what it will detect
* then compare the detect with the prediction
* calculate error (or surprise) level
* update the predictor network proportionally to the error

## Active Inference

The brain takes into account the rotation and movement of its sensors, when predicting the next detect.
Sometimes it shifts the internal image with the level of head rotation.

## Call tree theory
Details about [Call tree theory](https://www.ruf.rice.edu/~lngbrain/Farh/col.html)<br>

In this mode, each cortical column has 3 group of layers.

|Group|Function|
|--|--|
|L1,L2,L3|Represents the goal|
|L4|Input from Thalamus|
|L5,L6|Stores the latent action|

- The task arrives to the L1,2,3 of some columns. 
- It spreads to the other columns.
- From the environment, via the Thalamus, the different part of the current state arrives to the L4 of the columns.
- If the task in L1,L2,L3 can well handle the input, then the column becomes active, and the work starts.
- The L5,L6 layers represents the ongoing action while it is not completed or failed.
- The L5 even drives motors or next columns.
- The L6 feeds back to the Thalamus to implement state machine.

## Thalamo-Cortical loop as an engine

The Thalamo-Cortical-BasalGanglia system is Virtual Machine which is running Natural Intelligence engine:
- Cortical L6 layer loop provides permanent registers
- Each cortical layer performs calculations using association maps.
- L5 layers binds dynamically output of modules to inputs of other modules, implementing a calculation pipe.
- Basal Ganglia selects the winner assumptions.

## Subcortical survivor engine

The animals with much smaller NC can also act and survive.
Thalamo-Cortical loop might work as memory of 
- Patterns
- Structure from patterns at locations (with Thalamic association with other object parts) 
- Sequence of patterns (with Thalamic association of state with next)

The Basal Ganglia(BG) can help selecting the specific memory item from NC.<br>

The Subcortical Area (including the limbic system) can drive an animal even without NC. However, with NC the animal can 
- store patterns, structures and sequences.
- enter these into the subcortical areas for using them as action parameters (preparatory set)
