<details>
<summary><strong>Table of Contents</strong></summary>

- [Introduction](#introduction)
  - [Our Goal](#our-goal)
- [Asynchrony](#asynchrony)
  - [Waiting for the Initial Render](#waiting-for-the-initial-render)
- [Converting Classes to Jupyter Widgets](#converting-classes-to-jupyter-widgets)
- [Displaying Algorithm State](#displaying-algorithm-state)
- [Messages](#messages)
  - [Messages are asynchronous](#messages-are-asynchronous)
  - [Messages are in order](#messages-are-in-order)
  - [Send fewer, larger messages](#send-fewer-larger-messages)
- [Connecting Python Models to JavaScript](#connecting-python-models-to-javascript)
</details>

# Introduction

Unlike many Jupyter widgets, our Jupyter widgets require bidirectional communication - not only do we pass data from Python to generate rich, interactive HTML and JavaScript output, we also use user events triggered by that output to control the running Python code. To make matters worse, we would like, to the greatest extent possible, that the existing algorithms to be untainted by visualization code and also run in the terminal with minimal changes. This necessarily creates complications, and this document goes over what those are and how we chose to solve them. Pretty much everything here has no "right" solution, but we try to cover alternatives and why our approach is better.

## Our Goal

All the decisions we make reflect the following goal:

We want the user-facing algorithm code to be as close to pseudocode as possible. The existing code already has `display()` calls, which are intended to be used to synchronize the visualization with execution of the algorithm (in terminal, they will just print). We do not want to add visualization-specific code into the algorithms as much as possible; this will be confusing for the user. At the same time, we do not want to build in too much "magic" that may make the previous possible, but fail on the user if they do things a little differently; we prefer being explicit in these situations. Therefore, there is a tradeoff between adding more code to the algorithms versus doing magical things in the background to prevent the user from knowing the magic exists.

# Asynchrony

One of the things in common to all our widgets is that they allow the user to step through the algorithm, stopping after it calls `display()` (learn more about `display` [[here|All-about-display()]]). This means that our synchronous algorithms immediately become asynchronous. Were we to run this naïvely in the main thread, it would block the Jupyter kernel, never allowing us to run another cell. Worse, we wouldn't be able to send a message to the backend to unblock it, because the main thread also handles message processing! Clearly, we need to be able to run a function without blocking the main thread.

The approach we have taken is to run functions in a separate thread. There are other options, like using processes or making use of generators in the algorithm, but we found this to be the solution that allows for the fewest changes. 

Imagine the user enters the following inside a cell:

```py
a = BlockingDisplayable()
a.func_that_calls_display()
```

How do we get `func_that_calls_display` to be called in another thread? We don't want to modify the contents of that function (presumably, the algorithm)! One possibility is to monkey-patch the function; that is, when `BlockingDisplayable` is created, we replace `func_that_calls_display` with another function that first launches a thread and then calls that function. This way, the above code would work. Unfortunately, if the user added more functions that we previously didn't know the names of, this wouldn't work (there are also problems if we made _all_ functions start in a new thread).

Because we prefer explicit to implicit whenever possible, we use, throughout the algorithms, a decorator. This decorator is only necessary for functions that users _directly_ call (i.e. the function that starts the visualization). The calling code is exactly the same, but the implementation looks like this:

```py
@visualize
def func_that_calls_display():
    ...
```

By adding that one line, we gain a lot of power. We now have a way to explicitly "monkey-patch" our function, and as long as the user adds the decorator to each of their new functions, it would work on those, too. Having to remember to add this decorator of course creates more complexity for the user, but after analyzing all the possibilities, we found this to be the clearest, most transparent way to introduce asynchrony without resorting to too many magic or hacks.

The implementation of `@visualize` changes depending on the algorithm, but a basic implementation looks something like this:

```py
from threading import Thread
from functools import partial

def visualize(func):
    def wrapper(self, *args, **kwargs):
        self._thread = Thread(target=partial(func, self), args=args, kwargs=kwargs)
        self._thread.start()
    return wrapper
```

One more thing: there is actually no way to stop threads mid-execution! The intention is to generally do "cooperative threading", whereby the function that is running knows that it is run in a thread and periodically checks some flag to stop if necessary. But this would mean having a lot of extra code in the algorithm! It is somewhat possible to do this check inside each `display` call, but it still doesn't handle cases like infinite loops. In any case, currently we just ignore this issue. This indeed means that every time you run a cell, a new thread is created and never destroyed unless it happens to run to completion. We don't anticipate many performance issues using this approach, but it is a limitation of what we're doing.

## Waiting for the Initial Render

We explained above how we use the `@visualize` decorator to handle running code like this, without blocking the main thread:

```py
a = BlockingDisplayable()
a.func_that_calls_display()
display(a)
```

There is a bit more nuances to do this though. The problem here is that the model (`BlockingDisplayable`) and the function will be run immediately, even _before_ the corresponding view has been created and the visualization has rendered to the screen. This is true even if we swap the order of the two lines; rendering is delayed until the end of the cell. The net effect of this is that some `display` calls inside `func_that_calls_display()` are not received by the view –
 the model and the function sent us these messages _before_ we had a view to receive them, so they are lost.

What would work is to have two cells, one that creates and displays the visualization, and another that calls a function on it:

```py
a = BlockingDisplayable()
display(a)
```
```py
a.func_that_calls_display()
```

Unfortunately, this forces the user to run two cells in succession and is confusing. Ideally, we would like everything to work properly regardless if the user decides to call the function or display in a separate cell, or together.

The approach we have taken to solve this is by tracking if the model has any view rendered already (remember, each model can be viewed multiple times in different cells). We do this by introducing a new traitlet in our backend:

```py
_previously_rendered = Bool(False).tag(sync=True)
```

Now inside our `visualize` decorator, we check if the function should be called immediately (if the view is already created and so will receive our messages), or if we should wait:

```py
def visualize(func):
    """Runs a function in a background thread.

    This is meant to be used as a decorator and is required for all functions called directly in Jupyter.
    Otherwise, `display()` will block the main thread.

    Args:
        func (function): The function to run in the background.

    Returns: 
        The original function, wrapped such that it will automatically run
        when the Jupyter widget is rendered.
    """

    def wrapper(self, *args, **kwargs):
        if self._previously_rendered:
            self._thread = Thread(
                target=partial(func, self), args=args, kwargs=kwargs)
            self._thread.start()
        else:
            self._queued_func = {
                'func': partial(func, self),
                'args': args,
                'kwargs': kwargs
            }

    return wrapper
```

We use `partial` to ensure `self` refers to the object we expect. If the function should be queued, we store everything we need to call the function inside `_queued_func`.

Now to run the queued function when the view _is_ rendered, we send the render message on the frontend, and listen for that message in the backend:

```ts
render() {
    if (!this.model.get("_previously_rendered")) {
        this.send({ event: "initial_render" });
    }
}
```

```py
def handle_custom_msgs(self, _, content, buffers=None):
    super().handle_custom_msgs(None, content, buffers)
    event = content.get('event', '')

    if event == 'initial_render':
        self._previously_rendered = True
        queued_func = getattr(self, '_queued_func', None)

        if queued_func:
            func = queued_func['func']
            args = queued_func['args']
            kwargs = queued_func['kwargs']
            # Call the original function now
            self._thread = Thread(
                target=func, args=args, kwargs=kwargs)
            self._thread.start()
```

By using this method, we can support the case where functions are called immediately on the model in the same cell, or when the function is called in a different cell after the model is created.

# Converting Classes to Jupyter Widgets

Our algorithms already have a rich class hierarchy, yet we would like to be able to do this:

```py
a = AStarSearcher(search_problem)
a.search()
a
```

and see as output a search graph that we can interact with. However, as we found out in our [[Jupyter widget tutorial|adding-a-new-jupyter-widget]], there is quite a bit of boilerplate code that we need to add to get our widget registered within Jupyter and to establish message passing. As you may be already be tired of hearing, this adds code to our algorithm and we want to avoid that!

Our initial workaround was to simply create wrapper Jupyter widgets that internally created our algorithms for us. The problem is that now you must create an instance of the wrapper, not the algorithm, and it inhibits us from calling functions directly on the internal instance.

Instead, we now take advantage of the fact that all classes inherit from `Displayable`. We create a special `Displayable` for each algorithm type, which is a Jupyter widget, and set the class to inherit from this. This allows us to hide the Jupyter machinery inside the superclass, while still allowing the user to enter code like above, just like in the terminal. The tradeoff is having to switch imports when running it in the terminal to point to the catch-all `aipython.utilities.Displayable`, and add a `super().__init__()` call to ensure Jupyter sets up the widget. We decided to be very explicit and place our Jupyter-specific `Displayable`s inside the `jupyter` module.

# Displaying Algorithm State

As we mentioned earlier, `display()` is the only way for an algorithm to tell us that something has happened! The consequence of this is that if `display` isn't given enough information to update the visualization, there isn't much we can do. Consider if we had an algorithm where we want to display the most recently popped off neighbour:

```py
def some_func(self):
    while True:
        n = neighbours.pop()
        if n.type == 'goal':
            return
```

Since there is no `display` here, there isn't much we can do. In this case, we would have to add it:

```py
def some_func(self):
    while True:
        n = neighbours.pop()
        self.display(3, "Popped off neighbour", n)
        if n.type == 'goal':
            return
```

Now there are also some cases where you can _deduce_ the new state, even if it isn't given explicitly. Continuing from the above example:

```py
def some_func(self):
    self.display(3, "Neighbours:", neighbours)
    while True:
        n = neighbours.pop()
        self.display(3, "Neighbours:", neighbours)
        if n.type == 'goal':
            return
```

Here we are given the initial state of neighbours and the newly updated one. Were we to store the state of neighbours and compute the difference between that and the new one, we can find out which neighbour was removed. In cases like these, it may be worth requesting that a more direct `display` be added so you don't have to do this - if it's worth visualizing, it is probably worth knowing about in text, too!

# Messages

Sending messages between the frontend and backend gives us a lot of flexibility in terms of the functionality we can achieve, but there are a couple of things to keep in mind when using them.

## Messages are asynchronous

Messages are sent _asynchronously_, which can lead to unintuitive results.

Consider having a function in Python that requests from the frontend something that takes a lot of time to compute, such that you don't want to synchronize the traitlet until absolutely necessary:

```py
class JupyterWidget(DOMWidget):
    ...
    hard_computation_number = Float(0).tag(sync=True)

    def get_hard_task(self):
        self.send({'action': 'hard-task'})

        # Now use the updated value
        print(self.hard_computation_number)
```

```ts
class JupyterView extends widgets.DOMWidgetValue {
    public initialize() {
        super.initialize();
        this.listenTo(this.model, 'msg:custom', (obj: object) => {
            if (obj.action === 'hard-task') {
                 this.model.set('hard_computation_number', intense_computation());
            }
        });
    }
}
```

After sending the message, because it is asynchronous, `print(self.hard_computation_number)` executes immediately, printing `0`.

To get around this, we actually need to listen for the change in the value instead:

```py
from traitlets import observe

class JupyterWidget(DOMWidget):
    ...
    hard_computation_number = Float(0).tag(sync=True)

    def get_hard_task(self):
        self.send({'action': 'hard-task'})

    @observe('hard_computation_number')
    def _on_hard_computation_number_changed(self, change):
        print(change['new']) # Prints the right value
```

While this works, it means we can't actually do something like _return_ the changed value during the call of `get_hard_task()`. Unfortunately, there doesn't seem to be a way around this right now. If this functionality is necessary, we are forced to always update the traitlet so that it is available when we call `get_hard_task()` (this is what we do to synchronize the graph in the builder applets).

## Messages are in order

The good news is that messages do come in order, despite not being synchronous.

## Send fewer, larger messages

There is a fixed overhead for sending each message, and because they are asynchronous, mean that many messages sent close together may not arrive at the same time.

For example, say you are looping through neighbouring nodes to send a highlight nodes message:

```py
for node in neighbours:
    self.send({'action': 'highlightNode', 'nodeId': node.id})
```

The result of doing this is that nodes will be highlighted at slightly different times, as the messages come in. Instead, prefer sending one message that contains all the information needed:

```py
neighbours_to_highlight = []

for node in neighbours:
    neighbours_to_highlight.append(node.id)

self.send({'action': 'highlightNodes', 'nodeIds': neighbours_to_highlight})
```

This way, all nodes highlight at the same time, and the overhead of message passing is independent of the number of neighbours.

# Connecting Python Models to JavaScript

While traitlets can transparently handle synchronizing numbers, strings, and dictionaries, we can't hope that it will work automatically with our custom classes and data structures. Indeed, there are situations where this might not even be desirable - for example, while it may make sense to track x and y coordinates of search nodes on the frontend, it makes less sense to store these in Python because they are visualization-specific. 

Instead, we can have distinct representations for both the frontend and backend by converting the model into JSON (which can be synchronized since it is just a dictionary), then reconstructing it on the other side. We can then use a unique ID to reference this model afterwards, or re-apply this synchronization process if we need to update data directly. We provide a [[JSON Bridging]] guide that shows how we apply this conversion and how it works in practice.