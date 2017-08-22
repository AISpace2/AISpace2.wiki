<details>
<summary><strong>Table of Contents</strong></summary>

- [Introduction](#introduction)
- [Python Bridging](#python-bridging)
  - [To JSON](#to-json)
  - [Updating the Synced Model from Python](#updating-the-synced-model-from-python)
  - [What to Synchronize](#what-to-synchronize)
    - [Limitations](#limitations)
  - [From JSON](#from-json)
- [JavaScript Bridging](#javascript-bridging)
  - [Updating the Synced Model from JavaScript](#updating-the-synced-model-from-javascript)
- [Conclusion](#conclusion)
</details>

# Introduction

One of the fundamental problems we discussed when talking about [[Jupyter Technicalities|Jupyter-Technicalities#linking-python-models-to-javascript]] is: how do we synchronize models between Python and JavaScript? As a concrete example, imagine we have a small search problem, defined in Python:

```py
class SimpleSearchProblem():
  def __init__(self, start, arcs, goal):
      self.start = start
      self.arcs = arcs
      self.goal = goal

s = SimpleSearchProblem('a', {('a', 'b'), ('b', 'c')}, 'd')
```

We would like to get this model onto the frontend, so that it can be rendered and displayed inside a Jupyter notebook. Recall from our [[Jupyter widget guide|https://github.com/finaiized/aispace2/wiki/Adding-a-new-Jupyter-widget#python]] that traitlets are used to synchronize data between frontend and backend; in order to do so, we need to get this model into types traitlets can sync, like numbers, strings, or dictionaries. One possible solution is to create three traitlets, each synchronizing one of `start`, `arcs`, and `goals` as dictionaries; but this approach doesn't scale to a large number of properties, and you need to keep track of which traits form which model.

Instead, Jupyter (or rather, [ipywidgets](http://ipywidgets.readthedocs.io/en/latest/index.html)) provides a way to synchronize _any_ class, by JSON bridging - converting Python and JavaScript representations into intermediate JSON representations. You can think of this as converting an entire instance into JSON, which is then synced by a dictionary traitlet. Each side is responsible for converting to and from JSON into models they understand. This is also nice because it doubles as a "save format" for your model, one that you could export and later use to recreate your model. You can see the official documentation [here](http://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Low%20Level.html#Custom-serialization-and-de-serialization-on-the-Python-side), but we will go over it all here.

# Python Bridging

While it is possible to add methods to your existing Python models that know how to convert to and from JSON, because most models are already defined by the book and we [[try not to modify them|Jupyter-Technicalities#our-goal]], we instead create a separate file that is dedicated to converting to and from a particular (class of) models: for example, [`searchjsonbridge.py`](https://github.com/aispace2/aispace2/blob/master/aispace2/jupyter/search/searchjsonbridge.py) and [`cspjsonbridge.py`](https://github.com/aispace2/aispace2/blob/master/aispace2/jupyter/csp/cspjsonbridge.py).

## To JSON

Using our example class above, a converter to JSON may look as follows:

```py
def simple_search_problem_to_json(ssp, widget_model=None):
  if not ssp:
    return None
 
  return {
    'start': ssp.start,
    'arcs': [{'from': arc[0], 'to': arc[1]} for arc in ssp.arcs]
    'goal': ssp.goal
  }
```

If we run `simple_search_problem_to_json(s)`, we get:

```json
{
  "start": "a",
  "arcs": [
    { "from": "a", "to": "b" },
    { "from": "b", "to": "c" } 
  ],
  "goal": "d"
} 
```

It is worth noting that we aren't really returning _JSON_ per-se; instead, we are returning a Python dictionary that we carefully ensure can be serialized into JSON. That means we don't want to reference class instances, functions, or have cyclic relations. The second parameter, `widget_model`, is simply a by-product of how serialization methods are called by ipywidgets; it expects two parameters, but the second one is rarely used.

We can synchronize this to the frontend, as follows:

```py
from ipywidgets import DOMWidget
from traitlets import Instance

class JupyterWidget(DOMWidget):
  # ... _view_module, _view_name, etc.
  search_problem = Instance(
        klass=SimpleSearchProblem, allow_none=True).tag(
            sync=True,
            from_json=simple_search_problem_from_json,
            to_json=simple_search_problem_to_json)
  
  def __init__(self, problem):
      self.search_problem = problem
```

Now when `JupyterWidget` is created, it converts `search_problem` into JSON and makes it available to its corresponding frontend widget as a JavaScript object, under the same name. In Python, you can continue to use `search_problem` as you would use any instance of `Search_problem_from_explicit_graph`: the conversion to JSON happens transparently. We have also jumped the gun a bit and added the `from_json` argument, which we will cover [below](#from-json).

## Updating the Synced Model from Python

To check if an instance has been updated, ipywidgets uses a reference comparison. What that means is, if the `id()` of the instance has not changed, any changes to the instance will _not_ be synchronized. Unfortunately, this means if you change an attribute on an instance, such as changing the `goal` of our search problem, then the changes are not available on the frontend.

Instead, you must _replace_ the instance with a new one. The easiest way to do this is to use [`copy`](https://docs.python.org/3/library/copy.html). For example:

```py
import copy

# Triggers traitlet change, since the instance is different
self.search_problem = copy.copy(self.search_problem)
```

## What to Synchronize

As mentioned previously, you should treat the JSON representation of your model as a save format. That means you shouldn't synchronize internal state variables, or other information that you don't need to reconstruct your model. In our project, we reuse save formats, e.g. search problems and constraint satisfaction problems are converted to a general graph JSON format, to make things simpler during visualization.

Another thing to mention that we haven't done here is that we usually attach string IDs to each object in the exported JSON. This is so we have an easy way of referencing an object: if we wanted to send a message from JavaScript saying an arc was clicked, for example, we would send the ID. In Python, we would use that ID to map back to the original instance of the arc, then apply operations to it as necessary. Otherwise, we would have no way of indicating which arc was clicked.

What if `start` or `goal` weren't strings, and instead instances of a class `Node`? We have two options: one, we can force them to be strings by using `__repr__` or `__str__`; or, we could choose to synchronize only parts of the object (perhaps `Node.name` and an ID), then maintain a `Node->ID` mapping Python-side to still be able to select between `Node`s.

### Limitations

We aren't able to synchronize things like functions or object references. In these cases, ask yourself if it is really necessary: for example, to call a function on a Python object from JavaScript, instead of synchronizing the object and function, send a message to Python with the object ID and ask it to call the function for you.


## From JSON

Converting from JSON is just as easy to converting to JSON. For completeness, we show a simple implementation here.

```py
def simple_search_problem_from_json(json_dict, widget_model=None):
  arcs = [(arc['from'], arc['to']) for arc in json_dict['arcs']]
  return SimpleSearchProblem(json_dict['start'], arcs, json_dict['goal'])
```

# JavaScript Bridging

Because JSON and JavaScript (and therefore TypeScript) have such close ties, bridging JSON to JavaScript is usually the simpler task.

To start, let's define a `SimpleSearchProblem` on the frontend, which is quite similar to the one in Python. We have also defined the JSON converison methods inline, since they are reasonably simple:

```ts
class Arc {
  public from: string;
  public to: string;

  constructor(from: string, to: string) {
    this.from = from;
    this.to = to;
  }
}

class SimpleSearchProblem {
  public start: string;
  public arcs: Arc[];
  public goal: string;

  constructor(start: string, arcs: Arc[], goal: string) {
     this.start = start;
     this.arcs = arcs;
     this.goal = goal;
  }

  public toJSON() {
    return {
      start: this.start,
      arcs: this.arcs.map(arc => ({from: arc.from, to: arc.to})),
      goal: this.goal
    }
  }

  public static fromJSON(json: object) {
    const arcs = json.arcs.map(arc => new Arc(arc.from, arc.to));
    return new SimpleSearchProblem(json.start, arcs, json.goal);
  }
}
```

Now we simply have to tell ipywidgets to use our converters. To do this, inside our `DOMWidgetModel` (see our [[Jupyter widget guide|Adding-a-new-Jupyter-widget#jssrcmooviewermodelts]] for more info), we add a static property called `serializers`:

```ts
import * as widgets from "jupyter-js-widgets";

function serialize_problem(ssp: SimpleSearchProblem) {
    if (!ssp) { return null; }
    return ssp.toJSON();
}

function deserialize_problem(json: object) {
    if (!json) { return null; }
    return SimpleSearchProblem.fromJSON(json);
}

export default class SimpleSearchProblemViewerModel extends widgets.DOMWidgetModel {
    public static serializers = Object.assign(
      {
        search_problem: {
          serialize: serializeGraph,
          deserialize: deserializeGraph
        }
      },
      widgets.DOMWidgetModel.serializers
    );
    
    public defaults() {
        return { ... };
    }
}
```

Note that each key inside the `serializers` object is the name of the traitlet being synchronized. Now accessing our search problem from our view (`this.model.get("search_problem")`) returns an instance of `SimpleSearchProblem`.

## Updating the Synced Model from JavaScript

Like in Python, ipywidgets uses a reference comparison to determine if the instance has changed. Therefore, if we update properties of our instance without actually replacing the instance entirely, we will need to force changes to be synchronized by copying the instance. The easiest way to do a deep copy is to convert to JSON and back:

```ts
// Assuming we are inside the view
const existing_problem = this.model.get("search_problem") as SimpleSearchProblem;
this.model.set("search_problem", SimpleSearchProblem.fromJSON(existing_problem.toJSON()));
this.touch(); // Required to alert Jupyter of the change and associate changes to the view
```

# Conclusion

We have now seen how a Python instance can be re-created in JavaScript and vice-versa. To recap, whenever an instance is assigned to a Python `Instance` traitlet, it's `to_json` method is called, which converts the instance into JSON. That JSON is sent over to the frontend, where a `DOMWidgetModel`'s `serializers` property is used to look up the corresponding `deserialize` method. `deserialize` takes in the JSON and reconstructs an object in JavaScript. That completes the Python to JavaScript synchronization. Now when the corresponding JavaScript instance is updated, it calls its `serialize` method, which converts the instance to JSON; then it is sent over to the backend, where the `from_json` method is called to convert the JSON back into a Python instance.