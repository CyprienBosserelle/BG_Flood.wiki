Welcome to the BG-Flood wiki!
# Intro
BG-Flood is a Shallow Water equation model based on the St Venant formulation of [Basilisk](http://basilisk.fr/) but applied to a Block Uniform Quadtree memory structure on the GPU (based on [Vacondio _et al._](https://dl.acm.org/citation.cfm?id=3031292)).

The model is designed to simulate [flood/inundation](https://english.stackexchange.com/questions/131195/difference-between-flooding-and-inundation) caused by tsunami, river, rain or storm surge. The model does not (yet) include the effect of wind waves 

The master branch is at stage 4 of development with 5 stage planned as below
1. ~~Cartesian naive formulation~~
2. ~~Same but with some ease of use for modelling studies~~
3. ~~Block Uniform formulation at constant level with masked blocks (with a full swing of user friendly capabilities)~~
4. Static Block uniform Quad-tree formulation (i.e. adapted mesh at the first step only )
5. fully adaptive Block uniform Quad-tree formulation  (i.e. basilisk style wavelet refine)

# How to use the model
* [Manual](Manual)
* Tutorial
* [Examples](Examples)

# How to use/change the code
* Code map