<details>
<summary><strong>Table of Contents</strong></summary>

- [Introduction](#introduction)
- [Python Bridging](#python-bridging)
  - [To JSON](#to-json)
  - [What to synchronize](#what-to-synchronize)
    - [Limitations](#limitations)
  - [From JSON](#from-json)
- [JavaScript Bridging](#javascript-bridging)
</details>

# Introduction

One of the fundamental problems we discussed in talking about [[Jupyter Technicalities|Jupyter-Technicalities#linking-python-models-to-javascript]] is: how do we synchronize models between Python and JavaScript? As a concrete example, imagine we have a small search problem, defined in Python:

```py
class SimpleSearchProblem():
  def __init__(self, start, arcs, goal):
      self.start = start
      self.arcs = arcs
      self.goal = goal

s = SimpleSearchProblem('a', {('a', 'b'), ('b', 'c')}, 'd')
```

We would like to get this model onto the frontend, so that it can be rendered and displayed inside a Jupyter notebook. Recall from our [[Jupyter widget guide|https://github.com/finaiized/aispace2/wiki/Adding-a-new-Jupyter-widget#python]] that traitlets are used to synchronize data between frontend and backend; in order to do so, we need to get this model into types traitlets can sync, like numbers, strings, or dictionaries. One possible solution is to create three traitlets, each synchronizing one of `start`, `arcs`, and `goals`; but this approach doesn't scale to a large number of properties, and you need to keep track of which traits form which model.

Instead, the general approach we take here is JSON bridging - converting Python and JavaScript representations into intermediate JSON representations that can be synchronized using a dictionary traitlet. Each side is responsible for converting to and from JSON into models they understand. This is also nice because it doubles as a "save format" for your model, one that you could export and later use to recreate your model.

# Python Bridging

While it is possible to add methods to your existing Python models that know how to convert to and from JSON, because most models are already defined by the book and we [[try not to modify them|Jupyter-Technicalities#our-goal]], we instead create a separate file that is dedicated to converting to and from a particular (class of) models: for example, [`searchjsonbridge.py`](https://github.com/aispace2/aispace2/blob/master/aispace2/jupyter/search/searchjsonbridge.py) and [`cspjsonbridge.py`](https://github.com/aispace2/aispace2/blob/master/aispace2/jupyter/csp/cspjsonbridge.py).

## To JSON

Using our example class above, a converter to JSON may look as follows:

```py
def simple_search_problem_to_json(ssp):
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

It is worth noting that we aren't really returning _JSON_ per-se; instead, we are returning a Python dictionary that we carefully ensure can be serialized into JSON. That means we don't want to reference class instances, functions, or have cyclic relations.

We can synchronize this to the frontend, as follows:

```py
from ipywidgets import DOMWidget
from traitlets import Dict
from sspjsonbridge import simple_search_problem_to_json

class JupyterWidget(DOMWidget):
  # ... _view_module, _view_name, etc.
  json = Dict().tag(sync=True)
  
  def __init__(self, ssp):
      self.ssp = ssp
      self.json = simple_search_problem_to_json(ssp)
```

Now when `JupyterWidget` is created, it converts the `ssp` argument it receives into JSON and makes it available to its corresponding frontend widget as a JavaScript object, under the name `json`.

## What to synchronize

As mentioned previously, you should treat the JSON representation of your model as a save format. That means you shouldn't synchronize internal state variables, or other information that you don't need to reconstruct your model. Because it is relatively expensive to perform the conversion process and then synchronize it, you should prefer smaller JSON representations if possible. In our project, we also reuse save formats, e.g. search problems and constraint satisfaction problems are converted to a general graph JSON format, to make things simpler during visualization.

Note that every time we change our model, we need to explicitly re-run the conversion and synchronization process again -
 changes are _not_ automatically synced. (This is not true if you change the dictionary itself, but this is not advisable because then your model is not in sync.) This is rarely a problem because we almost never change the public properties of a model and require resynchronization.

Another thing to mention that we haven't done here is that we usually attach string IDs to each object in the exported JSON. This is so we have an easy way of referencing an object: if we wanted to send a message from JavaScript saying an arc was clicked, for example, we would send the ID. In Python, we would use that ID to map back to the original instance of the arc, then apply operations to it as necessary.

What if `start` or `goal` weren't strings, and instead instances of a class `Node`? We have two options: one, we can force them to be strings by using `__repr__` or `__str__`; or, we could choose to synchronize only parts of the object (perhaps `Node.name` and an ID), then maintain a `Node->ID` mapping Python-side to still be able to select between `Node`s.

### Limitations

We aren't able to synchronize things like functions or object references. In these cases, ask yourself if it is really necessary: for example, to call a function on a Python object from JavaScript, instead of synchronizing the object and function, send a message to Python with the object ID and ask it to call the function for you.


## From JSON

Converting from JSON is just as easy to converting to JSON. For completeness, we show a simple implementation here.

```py
def json_to_simple_search_problem(json_dict):
  arcs = [(arc['from'], arc['to']) for arc in json_dict['arcs']]
  return SimpleSearchProblem(json_dict['start'], arcs, json_dict['goal'])
```

# JavaScript Bridging

Because JSON and JavaScript (and therefore TypeScript) have such close ties, bridging JSON to JavaScript is usually the simpler task. In fact, if all we wanted is a plain JavaScript object (POJO), we don't have to do anything - the `Dict` traitlet automatically converts the dictionary into a POJO without any extra work on our part. Here, let's use a class instead and show how that would look:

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

Then we could take the object synchronized by our traitlet and call `SimpleSearchProblem.fromJSON(dict)` to convert it into a JavaScript class. The same caveats that applied to Python bridging apply here, namely that changes to `SimpleSearchProblem` are not synchronized unless you explicitly re-convert to JSON and [[set the traitlet|Adding-a-new-Jupyter-widget#setting-synchronized-variables-from-the-frontend]].