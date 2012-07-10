JSNetworkX provides the same interface as the original NetworkX library. All
functions and classes are available under the `jsnx` namespace. [Download `jsnetwork.js`](https://github.com/fkling/JSNetworkX/blob/master/jsnetworkx.js) and include it in your page:

```html
<script src="jsnetworkx.js"></script>
```

**Example:**

```js
var G = new jsnx.Graph(); // or just jsnx.Graph();
G.add_node(1);
G.add_nodes_from([2,3]);
G.add_edge(1,3);
```

For more information about the methods have a look at the [NetworkX](http://networkx.lanl.gov/) site for now.
You should definitely read  [Differences between Python and JavaScript](https://github.com/fkling/JSNetworkX/wiki/Differences-between-Python-and-JavaScript) to learn about the differences between the two implementations.