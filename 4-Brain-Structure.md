We don't review each published biological detail, just mention the key functions which are relevant to our model. <br>

## Locations in the brain

The academic literature uses the following location names originating from Latin:

|Name|At|
|--|--|
|Lateral|side|
|Parietal|side wall|
|Frontal|forehead|
|Ventral|front-down|
|Dorsal|back-up|
|Orbital|center|

These tags can be combined just as north-west.

## Brain structure 

Brain is a multi-level hierarchy from single cells to lobes:<br>
It consists of 2 hemispheres with slightly different responsibilities.
- Left:  Interpret, explain, speak, understand, fabricate history.
- Right: Present, Stick to world.

Each hemisphere contains a half of the Cerebellum and the Lobes of the Cerebrum.

## Cerebellum

It fine tunes the movement, the momentum and the dynamic balance of the body.
It has a lot small neural groups to handle many slightly different movement states separately.
People can live without Cerebellum.

## Lobes of Cerebrum

|Lobe|Function|
|--|--|
|Optic|Visual processing|
|[Temporal](https://en.wikipedia.org/wiki/Temporal_lobe)|Hearing and visual-audio integration|
|Lateral|Multi modal integration of detects, store current scene|
|Frontal|Action planning and execution|

## Important Brain organs
The name of many organs originate from early dissections, and mirrors the shape similarity of the organ to known a object.

|Organ|Abbreviation|Function|
|--|--|--|
|Neocortex|NC|Thinking|
|Thalamus|Thal|Relay station from detectors to NC or between NC cortical columns|
|BasalGanglia|BG|Select among competing actions|
|HippoCampus|HC|Episodic memory, world map, internal recorder|
|EntoRhinal cortex|ERC|Location tracking with grid, boundary cells|
|Brain stem|BS|Fundamental brain control and connection to body|
|Hypothalamus|HT|Day-night cycle, arousal, hearth rate, hormones|

Overview image from [Wiki Brain page](https://en.wikipedia.org/wiki/Human_brain)<br><br>
![](https://upload.wikimedia.org/wikipedia/commons/a/aa/1604_Types_of_Cortical_Areas-02.jpg)


## Neocortex
The neocortex has a size of a napkin unfolded. It contains regions of different responsibilities corresponding to the Lobe it resides.
The Cognitive Neuroscience studies the processes of the NC.

|Cortex|Abbrev|Function|
|--|--|--|
|Temporal|TC|1st order detect, high order modal abstraction|
|Pariteal|PC|Performs multimodal integration and stores scene in recurrent thalamo-cortical loop|
|Frontal|FC|First order motor control, high order behavior parameter recurrent store|
|Frontal Pole|FP|Maintains long term goals. Learns culture. Cooperates in society|

The regions have connected modules of different functions.<br>
It is important, because similar functions shall be implemented in the functional model of the Brain, with similar connections.<br>

### Location dependant characteristics
NC modules have a characteristic depending on their locations.
|Axis|Nature|Nature|
|--|--|--|
|Medial-lateral|Hot, motivation|Cold, logic|
|Front-back|motor, action, timing|detect, integrate|
|Dorsal-ventral|where,location,how|what, object|

### Functional NC modules
Their function also depends on which part of which subcortical organ they are connected to, such as Thalamus or BG.<br>
If you create agents, they need similar modules.

### Visual modules
|Module|Function|
|--|--|
|V1, V2, V4|Visual abstraction pipelines|
|IT|Object recognition|
|MT|Movement recognition|
|FFE|Differentiates between faces or any similar looking objects|

### Audio modules
|Module|Function|
|--|--|
|A1..A4|Audio abstraction pipeline, utilizing timed processing|

### Motor modules
|Cortex|Function|
|--|--|
|Motor|Has pyramid cells with meters long axons to the muscles|
|PreMotor|Higher level motor coordination|
|Suplementary|Motor planning extensions of actions|

### DLPFC: Dorso-Lateral Prefrontal Cortex
- As frontal, it is about actions.
- As lateral, it is more logical.
- As dorsal, it is mainly connected to dorsal part of Thalamus.

### VLPFC: Ventro-Laterial  Prefrontal Cortex
- As frontal, it is about actions.
- As lateral, it is more logical.
- As ventral, it is mainly connected to ventral part of Thalamus.

### OFC: Orbito Frontal Cortex
- As frontal, it is about actions.
- As orbital, it is about feelings.

### ACC: Anterior part of the Cyngulate Cortex
- It is in medial side of the cortex.

## Cortical Columns
Among others, [Montecastle published](http://www.nasonline.org/publications/biographical-memoirs/memoir-pdfs/mountcastle-vernon.pdf) that the neocortex is composed of thousands of cortical columns. These columns has very similar size, internal structure and external connectivity method.
- Around 100 neurons form a Minicolumn in Neocortex.
- Around 1000 Minicolumns form a Cortical Column.
- Each Cortical Column has 5-6 layers with similar role in the column.

The intelligence leap of mankind can be connected to the immediate increasing number of the Cortical columns in the Brain.

### Cortical column layers
The human cortical column is composed of 6 layers. The layers from surface to deep are numbered:

|Layer|Function|
|--|--|
|L1|Far-range cross-connection to other cortical columns|
|L2|Medium-range cross-connection to other cortical columns|
|L3|Near-reange cross-connection to other cortical columns|
|L4|Input from Thalamus-the-relay, stellar cells|
|L5|BG loop and chain the output to next cortical columns forming a computational pipeline, pyramid cells|
|L6|Thalamic recurrent loop back to this cortical column to form a small FSM handling time dimension, pyramid cells|

## Subcortical organs
These organs lay under the Neocortex, and form more ancient organs, including the [Limbic system](https://en.wikipedia.org/wiki/Limbic_system) system.
The Affective Neuroscience studies the behaviour of these areas.

### ERC: Entho-Rhynal Cortex, Grid cells
ERC collects the location relevant info: its structure and boundaries. <br>
It has among all:
- Grid cells binds location to the NC episode
- Boundary cells

### Grid cells 
- are used in representing location of the animal.
- have bell activation curves around a grid point.

There are more grid cell groups <br>
Cells of a group are active on one size grid with one rotation.<br>
In general, cells of group_i are active by size_i with rotation_i.<br>

### HC: Hippocampus
HC is responsible for instantly storing new episodes.<br> 
- gets input from the ERC
- applies pattern separation in DG to avoid interference among similar events <br>
- stores the pattern in CA3
- auto-completes the pattern in CA3
- reconstruct original pattern from the internal format in CA1
- send output back via ERC.
- rest of the brain activated by ERC to remember the original memory.

|HC Module|Function|
|--|--|
|DG|Gets the input from ERC. Learn common part of the episodes, and separates patterns for CA3|
|CA3|Auto-associator, learn and auto complete unique part of episodes|
|CA1|Decode a completed episode and send to NC via ERC|

### Hipocampus and Place cells
ERC Grid cells are the input to place cells.<br>
Place cells detect constellation of grid cells.<br>
One cell of each group is active on one location of the room.<br>
The room is covered by constellations of one cell from each group.<br>
Place cells can even integrate other info, such as weather or social or mental conditions.<br>

### Thalamus
- Inputs from all parts of the cortex and subcortical areas. 
- Exists similarly in animals with much smaller neocortex than human one.

It works with cerebral cortex to create feedback by 
- passing info from NC column to other NC column L4 neurons.
- with integration occuring both in the thalamic and cortical centers.
Info flow is mediated by action of its supragranular cells, 
while additional info from external/internal environment is integrated by Thalamus.

It takes part in decision making as implements two pathways:
- Direct Pathway (Go) supports continuing an action.
- Indirect pathway (NoGo) stopping the action.

### Thalamo-Cortical-BG loops
Brain implement computations via cooperation of Thalamus, NC and BG.<br>
Using the data storage feature of L6-Thal connection, you can imagine NC az an excell sheet.<br>
The excell cells are the cortical columns, and calculations are the interconnections among them.<br>
The BG helsp selecting the calculaton with the most promising result.

The NC-BG-Thalamic loops:
|Organ|1|2|3|4|5|
|--|--|--|--|--|--|
|NC|Motor|OculoMotor|PFC|OrbitoFrontal|Cingulate|
|BG|Putamen|Cuadate|Cuadate|Cuadate|VStrat|
|Thalamus|VL|VA/MD|VAMD|VAMD|MD|

BG controls the NC action selection
- Includes cognitive abstract modules from higher-level cognitive PFC.
- OFC encodes REWARD associated with possible stimulus outcomes. BG drive updating of these representations by of contingencies in the env. 
- ACC encodes COST (time, effort, uncertainty) of motor actions, BG help control updating these costs. 
- BG connects to more abstract frontal areas as controlling working memory updating

### Corpus callosum
It connects the similar organs of the left and right hemisphere of the brain.
For eppileptic patients it was surgically cut in the past.
