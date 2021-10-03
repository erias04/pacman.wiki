## Here are a couple of explanations for setup.js:

On the very top is the basic layout: here 20 by 20 px. One pixel is either 0 = none or 1 = block. After that is the Directions in which paceman is able to go. There are ArrowLeft, ArrowUp, ArrowRight and ArrowDown are used to move paceman left, up, right, down. They all have a different code and movement codex. 
The next constant OBJECT_TYPE declares which object we are using. Options: blank = nothing, wall = block, dot = coins, ghosts, pill = larger yellow dot, paceman = paceman itself, ghost = ghost itself, scared = scared ghosts, ghostlier = lair. 
The next constant is called CLASS_LIST, it declares if it is a block, where paceman starts and so on. It is mainly used to create LEVELS.
There is currently only one Level (named: LEVEL) but who knows what I will code in the future. The Level are build with CLASS_LIST. One row consists of 20 elements (block, none, paceman, ghosts). 

#### Contributor: 
© [@erias04](https://github.com/erias04)
