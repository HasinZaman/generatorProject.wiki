# 1. Theory

# 2. How to use
## 2.1 Ground Manager
![Image of the ground manager ](https://i.imgur.com/sDqi9j2.png)
### 2.1.1 Chunk Prefab
####Chunk Prefab
contains a prefab of the chunk object. This object shouldn't be changed or modified unless the replacment has the chunk.cs script or a class that is a child of chunk.

### 2.1.2 Noise Settings
#### Seed
Seed controls the seed used for each [Perlin noise](https://github.com/HasinZaman/generatorProject/wiki/Perlin-Noise) object.

### 2.1.3 Generation Settings
#### Lerp Cond
Lerp is a short hand for linear interpolation. By checking Lerp Cond to true, the [getVerticesLerp](https://github.com/HasinZaman/generatorProject/wiki/Marching-Cubes#2213-marchingcubescompute-script) function will be used instead of [getVertices](https://github.com/HasinZaman/generatorProject/wiki/Marching-Cubes#2213-marchingcubescompute-script). As a result, the final mesh becomes rounder and less boxy.

#### Chunk Dimensions
Chunk Dimensions is the variable responsible for storing how chunks will be generated.

#### Distance Per Node
Distance per node is responsible for declaring the required distance between every [node(vertice)](https://github.com/HasinZaman/generatorProject/wiki/Marching-Cubes).

#### Total Nodes Per Chunk
Total Nodes per Chunk is responsible for defining how the nodes in a given chunk is organized.

### 2.1.4 Chunks
#### GenerateChunks
When pressed every chunk is generated and rendered.

#### Reset Nodes
When pressed ever chunk gameobject is removed from the game. In turn resetting the environment to a state before chunks were generated.

#### Randomize Nodes
When pressed, the nodes in each chunk are updated

#### Save file Name
This is a text field used to save and load .world files. The field is used by the **Save ground** and **load ground**

#### Save Ground
When pressed the chunks that were generated are exported into a .world file. If a file with the same name exists, then that given file will be over written. Saving is also a very intensive process and for especially large worlds, it might take a couple seconds to save.

#### Load ground
When pressed the a .world file is parsed and the data in the given file will be used to create chunks. If the given file does not exist, then nothing will occur.

# 2.2 Chunk
# 3. Implementation
## 3.1 World File