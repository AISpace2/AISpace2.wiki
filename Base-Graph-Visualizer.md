<details>
<summary><strong>Table of Contents</strong></summary>

- [Introduction](#introduction)
- [Common Functionality](#common-functionality)
- [Custom Nodes](#custom-nodes)
- [Custom Edges](#custom-edges)
</details>

# Introduction

Most of the visualizations in AISpace2 are based around a graph, so we introduced `GraphVisualizerBase`, a Vue component that makes creating custom graph visualizations easier. One of the problems we wanted to solve in creating `GraphVisualizerBase` was to make it flexible enough to support different node and edge types - each of which may have it's unique colour, hover effects, and text - while reducing the amount of duplicated code each visualizer has to implement.

`GraphVisualizerBase` makes use of [slots](https://vuejs.org/v2/guide/components.html#Content-Distribution-with-Slots) (both named and scoped) in order to provide a lot of functionality transparently. We encourage you to read the [`GraphVisualizerBase.vue`](https://github.com/AISpace2/AISpace2/blob/master/js/src/components/GraphVisualizerBase.vue) file for documentation, as we will not cover all the details here (including which props it accepts). Instead, we present a broader overview.

# Common Functionality

`GraphVisualizerBase` provides a few main things for all components that use it:

- Node dragging
- Resizing (of the visualization area, as well as responding to window resize events)
- Graph layout (positioning of nodes/edges)
- Event handling (sends events when a node/edge has been clicked)

Having the graph visualizer lay out nodes for you is very powerful, because it allows you to throw any graph into it and have it render nicely. All you have to do is pass in a `GraphLayout` object to specify what layout method you'd like to use. It also allows for seamless re-positioning of the graph whenever the window width shrinks, or the graph is resized to make it taller.

# Legend
Labels can be added into the `labelDictionary.ts` then passed into the vue file of the graph. For example, for searchVisualizer's graph. The details of implementing (using search as an example) will be described in the next few paragraphs.

In `labelDictionary.ts`, first add the applied color's hex into the COLOR object. Then add search's labels and their corresponding colours in label.search as key-value pair: label text as key and color as value. Note that the vue file will read the label text and colors separately as two arrays, assuming they match in order. Hence keeping the data structure as a dictionary/object is more of a code organization than for implementing requirement. Thus, to actually let the graph's vue file read, export the keys and values separately as demonstrated in '`labelDictionary.ts` file. 

In `SearchVisualizer.ts`, all we need to do is to pass in the exported keys and values of the label into vue file for displaying. This can be achieved by simplying importing the exported keys and values from labelDictionary and add them in render()'s SearchVisualizer.vue's constructor with legendText and legendColor as keys.

In `SearchVisualizer.vue`, we accept the label input by simple adding two class properties - legendText and legendColor, both are string array. Pass the two variables in GraphVisualizerBase in the template as such
`<GraphVisualizerBase :legendColor="legendColor" :legendText="legendText">`
And you got a label.

# Custom Nodes

All nodes are automatically wrapped inside `GraphNodeContainer`, which handles and generates mouse events like "mousedown", "click", or "dragstart", and also completely handles the positioning of each node. What this means is that your node components do not have to worry about positioning themselves. However, you may need to shift the node's origin to its centre, relative to its own coordinate system, since node positions indicate the centre of where the node should be placed.

In order to render your nodes, simply nest it under the slot named `node`:

```html
<GraphVisualizerBase :graph="..." :layout="..." ...>
    <template slot="node" scope="props">
        <ellipse cx="0" cy="0" rx="20" ry="10" fill="white"></ellipse>
    </template>
</GraphVisualizerBase>
```

This will cause the graph to render a white ellipse for each node at the correct position.

The `scope="props"` line assigns all the properties passed to the slot to an object named `props`. You can tell which props are passed down by looking inside `GraphVisualizerBase`:

```html
<slot name="node" :node="node" :hover="node === nodeHover"></slot>
```

This would indicate the node slot has `props.node`, and `props.hover`. We can use these props for any purpose: for example, if we wanted to change the fill to black when hovered on, we could use:

```html
<GraphVisualizerBase :graph="..." :layout="..." ...>
    <template slot="node" scope="props">
        <ellipse cx="0" cy="0" rx="20" ry="10" :fill="props.hover ? 'black' :'white'"></ellipse>
    </template>
</GraphVisualizerBase>
```

By combining slots with your choice of props, you can see how you can quickly create graphs with entirely different nodes easily.

# Custom Edges

Rendering edges is much the same as rendering nodes, but edges are not positioned automatically - instead, they are given x and y positions, representing the centre of the source and target node.

```html
<GraphVisualizerBase :graph="..." :layout="..." ...>
    <!-- ... your node slot -->
    <template slot="edge" scope="props">
        <line :x1="props.x1" :x2="props.x2" :y1="props.y1" :y2="props.y2" stroke="black"></line>
    </template>   
</GraphVisualizerBase>
```

Because the provided positions are to the _centre_ of the node, this creates difficulty when you need to draw an edge right to the outside of the node. Edges are drawn before nodes, so in simple cases, as with edges that have no head or tail, this "just works" because the node correctly occludes the edges and make them appear as if they were drawn just to the outside edge. On the other hand, adding an arrowhead means we cannot use this approach; you can see how this was handled in [`DirectedEdge.vue`](https://github.com/AISpace2/AISpace2/blob/master/js/src/components/DirectedEdge.vue), which is much, much more complex.