<details>
<summary><strong>Table of Contents</strong></summary>

- [Introduction](#introduction)
- [Display Levels](#display-levels)
- [Matching `display()`](#matching-display)
- [Blocking](#blocking)
</details>

# Introduction

Any algorithm that inherits from `Displayable` receives a method in common: the `display()`, which is intended to output the current state of the algorithm and is used as a hook to allow different visualizations to update, whether that be by printing out the text to console or updating interactive widgets, like we do here. Because `display()` is so prevalent across the algorithms, and because how it works can tell us a lot about how we use Jupyter, it is worth dedicating a page to.

The signature of `display()` is as follows:
```py
display(self, level: int, *args, **kwargs)
```

# Display Levels

The level of each `display()` has specific meaning. It is important to use the right level to ensure stepping through the algorithm will work as the user expects. All higher levels include everything in the levels below it (e.g. level 3 includes the output of level 0-2).

|Level|Description|
|-----|-----------|
|0|Display nothing. Also stands for Auto Arc Consistency mode in Arc Consistency algorithm.|
|1|Display solutions (never anything that happens repeatedly)|
|2|Display the values as they change (little detail through a loop)|
|3|Display more details|
|4|Display all details|

The levels of display allow users to specify how much detail they want outputted from the algorithm. `Displayable` provides a member `max_display_level` that can be used to configure this behaviour. For example, if `max_display_level = 3`, the implementation of `display()` should skip any `display()` with level 4.

# Matching `display()`

You will notice that the signature of `display()` only specifies `level`, and leaves everything else up to you: this gives a lot of flexibility, but it also means that the code updating the visualization must listen for an _exact_ combination of calls. This is very brittle, but all other proposals, like adding keyword arguments to specify all information needed to update the visualization, add a lot of additional code to each algorithm. In other words, this is basically the least amount of code we can get away with! (We could also use constants, which is a bit indirect for the user, but may be a better option.)

For example, if we had this `display()` call inside an algorithm:

```py
def func(self):
    self.display(3, "New value:", 4)
```

The code inside our `Displayable`s that are also Jupyter widgets would look something like this:

```py
def display(self, level, *args, **kwargs):
    if args[0] == 'New value:":
        value = args[1]

        # Now update our visualization, e.g.
        self.send({ 'action': 'value-updated', 'value': value})
```

You can see how this can break easy, especially with more arguments:

```py
self.display(3, "Added arc", arc, "to make the frontier", frontier, "with lowest cost", frontier.lowest_cost())
```

For more information examples, see [here](https://aispace2.github.io/AISpace2/tutorial.html#tutorial-faq-what-how-display).

# Blocking

We mentioned in [[Jupyter Technicalities|Jupyter-Technicalities#asynchrony]] how we deal with asynchrony. This is important, because `display` turns our synchronous algorithms into asynchronous ones, by way of waiting for user input to advance to the next `display()`.

Let's go into more technical detail. We use [`threading.Event`](https://docs.python.org/3/library/threading.html#event-objects) as a lock to block our thread from continuing execution whenever `display()` is called (if the level is right). This is a better approach than polling, because it consumes less resources and doesn't have the problem where, if you set the poll time too long, you still have to wait out the delay for your changes to register.

```py
import threading

class Displayable(DOMWidget):
    def __init__(self):
        super().__init__()
        self.on_msg(self._handle_msgs)
        self._event = threading.Event()

    def display(self, level, *args, **kwargs):
        ...
        self._event.wait()
```

Now, when the user clicks a button in the frontend, we send a message to the backend to alert it of this event. Note that this message is sent to the main thread in Python, which is _not_ blocked. Inside the message handler in Python, we use our reference to `threading.Event` and unblock the lock. (If this message passing is unfamiliar to you, see [[here|Adding-a-new-Jupyter-widget]].)

```py
class Displayable(DOMWidget):
    ...
    def _handle_msgs(self, _, content, buffers):
        if content.event == 'continue':
            self._event.clear() 
            self._event.set() # If we don't set it again, the next wait() will not wait
```