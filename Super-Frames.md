**Super-Frames** allow for large, non-contiguous areas to be moved without requiring frame blocks to be adjacent to every item. 


<img src="https://i.imgur.com/Qh3eiz0.png?1">
<div class="caption"><i>By constructing a cubic frame with Super-Frame Edge blocks at its edges, and Super-Frame Corner blocks at its corners, we are able to move the contained Stone blocks without any touching frames.</i></div>

## Super-Frame Components

Super-Frames are composed of both **Super-Frame Edge** blocks, and **Super-Frame Corner** blocks arranged in a cuboid as above. In order to function, each Corner of the cuboid must be connected to exactly 3 other Corner blocks via interceding Edge blocks. A minimum of 1 Edge block is required between each corner, making the minimum dimensions of a Super-Frame (3x3x3). 
By these restrictions, the frame is restricted to a cuboid shape (It is not required to be exactly cubical).

</div><img style="float:left" src="https://i.imgur.com/v5OXCd9.png?1"/>


<div>The Super-Frame moves all blocks within its bounds, including those that are aligned with the Edge Pieces. As such, a (3x3x3) Super-Frame can move a total of 7 blocks.

In order to move the Super-Frame, your desired Pusher/Puller must:
* Be targetting either a Super-Frame Edge, or corner block, 
* Not obstruct either the Super-Frame or its contained blocks once they are moved,
* Have the regular Pusher/Puller requirements fulfilled.

It should be noted that if a Pusher/Puller is used within the Super-Frame, it moves the contained blocks as though the Super-Frame is not surrounding it. Thus, systems of both Super-Frames and regular frame blocks can be nested within each-other to create complex machines.

The Super-Frame is also able to interact with blocks outside of its range if it has regular Frame Blocks extending from its bounds.

Both Super-Frame Edges and Corners may touch an already-formed Super-Frame, however they will not be able to create a new Super-Frame