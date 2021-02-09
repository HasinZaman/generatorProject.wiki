# 1. Theory

A marching cubes algorithm is a method of generating a 3d meshes based on set of active and inactive nodes. The nodes are positions on the shared vertices of a set of cubes. The algorithm looks at every cube and based on whether the vertices(nodes) are active or inactive, draws the specific triangles required for that given perpetuation of active and inactive vertices(nodes).

# 2. Implementation
## 2.1 Current
The marching cubes algorithm implemented uses the features provided by unity to run on GPU. This is done by using compute shaders to calculate the triangles required for multiple cubes at a given instance.

### 2.2.1 Key methods/classes/scripts
#### 2.2.1.1 updateMesh() method

The update mesh method creates a connection from the CPU to the GPU. The connection is used to transfer and receive information. In which the values of vertices are transferred; while the outputted triangles are received. After the information is received, the update mesh method uses the information provided by the GPU to create a mesh.

#### 2.2.1.2 nodes class

the nodes class is responsible for storing and manipulating the value of vertices.

All the nodes are stored in float[] core and float[]n. core is responsible for dealing with nodes that are belong the current set of cubes. n is responsible for storing the values of neighboring chunks (other set of cubes).

The remaining methods exist in order to manipulate and return the value of n or core.

#### 2.2.1.3 marchingCubes.compute script

marchingCubes.compute is the script that runs on the GPU. getVertices and getVerticesLerp are the two functions that are used in order to get the triangles required to make a mesh. In which the former leads to a more boxy mesh; while the latter uses a linear interpolation to create a rounder mesh.

#### 2.2.1.4 marchingCubesTables.compute script

marchingCubesTables.compute is a script used by marchingCubes.compute. The script contains array for the purpose of storing each permutation of a cubes, indexToVertice converter and other key arrays required in marchingCubes.compute.

## 2.2 Past Versions
### 2.2.1 Single Threaded CPU Processing

The first version of the marching cubes algorithm ran on a single thread. Even though this implementation was the easiest to implement, it however has the most limitation compared to it's successor implementations. The marching cubes algorithm is a process intensive algorithm in which cubes that need to be checked increases with the function O(x*y*z); where x, y, z represent the number of cubes in the x, y and z axis. let n = x and assuming x = y = z then O can be simplified to O(n^3). As the more cubes are added to each axis, the algorithm needs to exceptionally more work in order to create a mesh. As a result, even though this implementation was was the easiest to create, it was limited by the number of cubes it can check without a significant decrease in performance.

### 2.2.2 Multi Threaded CPU processing

The second version of the marching cubes algorithms ran on multiple threads. This allowed more cubes to be checked before there is a drop in performance. However, the gains from using multiple threads were minimal. The big O notation for this implemented can be represented with O(n^3/t); where t is number of threads. The number of threads are limited to the number of threads the CPU has available. If every available thread is being used and each thread is required to check a very large group of cubes; it is very likely many computers will freeze until the calculation have been completed. This issue can be mitigated by leaving a certain amount of threads un used. As a result, this increases the time required to execute the algorithm.

### 2.2.1 GPU processing

The third and current version of the marching cubes algorithm runs on the GPU. In which the algorithm uses unity's compute shaders to check multiple cubes. Unlike previous implementation in which only a single or a handful of threads were being used to go through a set of cubes, the GPU can run 10s or hundreds of threads for the purpose check a set of cubes. As a result, the big O notation for this implementation is O(n^3/(x*y*z)); where x, y and z are the dimensions of the set of threads allocated for the algorithm. The function O can be simplified by assuming that t = x and x = y = z; in which O(n^3/(x*y*z)) becomes O(n^3/t^3). Since, t is a constant O(n^3/t^3) becomes O(n^3/t). When compared to the previous implementation, it seems the O functions are the same. However, the sheer number of threads available for the current implementation, easily out performs the previous version. In previous implementation, the algorithm would take a second or two to look over a 10 by 10 by 10 set of cubes. However, the current version can easily compute 50 by 50 by sets. However, a limitation is reached when cube sets get larger than 50 by 50 by 50; in which, certain GPU will run into memory problems.

# 3. Uses
## 2.1 [Ground Generation](https://github.com/HasinZaman/generatorProject/wiki/Ground-Generation)
One of the uses for the marching cubes algorithm is to create a 3d terrain. [ground generation](https://github.com/HasinZaman/generatorProject/wiki/Ground-Generation) can be done using multiple different methods. One such method is by using a plane and raising points in the given plane. However, the stated method of [ground generation](https://github.com/HasinZaman/generatorProject/wiki/Ground-Generation) is a simple approach that is fails to create terrain that is multi-dimensional. However, the use of marching cubes for the purpose of [ground generation](https://github.com/HasinZaman/generatorProject/wiki/Ground-Generation) allows for more dynamic 3d terrain with caves, overhangs and other multi-dimensional terrain.