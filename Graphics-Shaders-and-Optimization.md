####For this research journal, shaders and compilers will be looked at. Specifically shader languages that allow for an easier time when creating custom shaders, a look into optimization will also be included.
		
##Paper 1
###A system for rapid exploration of shader optimization choices
We present Spire, a shading language and compiler framework that facilitates rapid exploration of shader optimization choices (such as frequency reduction and algorithmic approximation) afforded by modern real-time graphics engines. Our design combines ideas from rate-based shader programming with new language features that expand the scope of shader execution beyond traditional GPU hardware pipelines, and enable a diverse set of shader optimizations to be described by a single mechanism: overloading shader terms at various spatio-temporal computation rates provided by the pipeline. In contrast to prior work, neither the shading language's design, nor our compiler framework's implementation, is specific to the capabilities of any one rendering pipeline, thus Spire establishes architectural separation between the shading system and the implementation of modern rendering engines (allowing different rendering pipelines to utilize its services). We demonstrate use of Spire to author complex shaders that are portable across different rendering pipelines and to rapidly explore shader optimization decisions that span multiple compute and graphics passes and even offline asset preprocessing. We further demonstrate the utility of Spire by developing a shader level-of-detail library and shader auto-tuning system on top of its abstractions, and demonstrate rapid, automatic re-optimization of shaders for different target hardware platforms.

[Web link](http://doi.acm.org/10.1145/2897824.2925923)
 

##Paper 2
###Interactive shader development
Since the introduction of programmable graphics hardware, the creation of shader programs has played an increasingly important role in real-time graphics. Programming shaders is no trivial task, and this has led to the introduction of graphical shader editor tools. Using these tools, shaders are authored by connecting nodes and building a shade tree.

In this paper we present an improved approach to real-time graphical shader authoring that removes several programming difficulties. Our approach automatically handles type- and geometrical space transformations by using intelligent variables as connection slots in the nodes. Our work also offers workflow enhancements for a more interactive creation process. When shaders are to be used in interactive applications such as games, they need to be optimized. Therefore we present a scheme for automatic optimization in two steps; first optimal code placement and second optimization of inserted transformations. Performance will be compared to hand-optimized programs.

[Web link](http://doi.acm.org/10.1145/1274940.1274959)


##Paper 3
###Shader development at OLM
Recently our studio started using Arnold renderer to create cinematics for games. It was not an easy task for artists to optimize shader parameters for a modern renderer because they were not familiar with it. In this paper we describe the challenges we had and how our shaders were developed to tackle this situation.

[Web link](http://doi.acm.org/10.1145/2818419.2818423)


##Paper 4
###Semiautomatic shader code generation for rendering voxelized polygonal models
Voxelization is an important basic operation for many applications in computer graphics and related areas. We describe a voxelization method for general, complex models, which generates a high-resolution volume in a single pass. One interesting application is the simultaneous display of all layers of a model, e.g., in illustrative visualization. Due to the representation of the voxelization data as bitstrings encoded in multiple textures, writing rendering code based on it can be a tedious task. We therefore, present an automated code generation technique that abstracts and encapsulates binary data access. This allows us to quickly write programs that generate renderings based on voxel data; we call these "voxel shaders".

[Web link](http://doi.acm.org/10.1145/1342250.1357026)


##Paper 5
###A system for rapid, automatic shader level-of-detail
Level-of-detail (LOD) rendering is a key optimization used by modern video game engines to achieve high-quality rendering with fast performance. These LOD systems require simplified shaders, but generating simplified shaders remains largely a manual optimization task for game developers. Prior efforts to automate this process have taken hours to generate simplified shader candidates, making them impractical for use in modern shader authoring workflows for complex scenes. We present an end-to-end system for automatically generating a LOD policy for an input shader. The system operates on shaders used in both forward and deferred rendering pipelines, requires no additional semantic information beyond input shader source code, and in only seconds to minutes generates LOD policies (consisting of simplified shader, the desired LOD distance set, and transition generation) with performance and quality characteristics comparable to custom hand-authored solutions. Our design contributes new shader simplification transforms such as approximate common subexpression elimination and movement of GPU logic to parameter bind-time processing on the CPU, and it uses a greedy search algorithm that employs extensive caching and upfront collection of input shader statistics to rapidly identify simplified shaders with desirable performance-quality trade-offs.

[Web link](http://doi.acm.org/10.1145/2816795.2818104)


##Paper 6
###3D graphics hardware and role of shaders
The hardware support for conceptual representation of 3rd dimensional real world scenario in 2-dimensional display device has enhanced. This enhancement is implemented by low-level programs respective to particular modules of graphics device to carry out calculation accordingly. This paper explains the working and data flow structure within the functional modules of hardware and respective shaders low-level programs as to present the virtual 3-Dimensional world on 2-Dimensional device.

[Web link](http://ieeexplore.ieee.org/document/6832355/)