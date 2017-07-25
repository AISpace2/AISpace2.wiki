<details>
<summary><strong>Table of Contents</strong></summary>

- [Introduction](#introduction)
- [The Minimal Setup](#the-minimal-setup)
  - [Python](#python)
    - [`aispace2/moowidget.py`](#aispace2moowidgetpy)
  - [TypeScript](#typescript)
    - [`js/src/MooViewerModel.ts`](#jssrcmooviewermodelts)
    - [`js/src/MooViewer.ts`](#jssrcmooviewerts)
  - [Exporting](#exporting)
  - [Result](#result)
- [Adding and Synchronizing State: Python variables to JavaScript](#adding-and-synchronizing-state-python-variables-to-javascript)
  - [`aispace2/moowidget.py`](#aispace2moowidgetpy)
  - [`js/src/MooViewerModel.ts`](#jssrcmooviewermodelts)
  - [`js/src/MooViewer.ts`](#jssrcmooviewerts)
  - [Result](#result)
- [JavaScript → Python Communication](#javascript-python-communication)
  - [`aispace2/moo_widget.py`](#aispace2moo_widgetpy)
  - [`js/src/MooViewer.ts`](#jssrcmooviewerts)
  - [Result](#result)
- [Python → JavaScript Communication](#python-javascript-communication)
  - [`js/src/MooViewerModel.ts`](#jssrcmooviewermodelts)
  - [`js/src/MooViewer.ts`](#jssrcmooviewerts)
  - [`aispace2/moo_viewer.py`](#aispace2moo_viewerpy)
  - [Result](#result)
- [Setting synchronized variables from the frontend](#setting-synchronized-variables-from-the-frontend)
  - [`js/src/MooViewerModel.ts`](#jssrcmooviewermodelts)
  - [`aispace2/moowidget.py`](#aispace2moowidgetpy)
    - [`js/src/MooViewer.ts`](#jssrcmooviewerts)
  - [Result](#result)
- [Closing Words](#closing-words)
</details>

# Introduction
We'll go over the process of creating a new Jupyter widget, starting from the minimal code needed to get something on the screen to adding bidirectional communication. A Jupyter widget allows Python objects to have rich, HTML and JavaScript representations, instead of just plain old text as you would expect if you ran the same thing in the command line. All the file paths reference the root of this project, so you can follow along.

# The Minimal Setup
Let's say we want to add a new widget, called `MooWidget`. Our goal is to be able to create an instance of `MooWidget` and see "Moo" as output:

![First Jupyter widget displaying 'Moo'](images/moo-jupyter-widget-1.png)

## Python

### `aispace2/moowidget.py`

Let's start by setting up a simple class in Python, which we will refer to as our "backend". Jupyter widgets use [traitlets](http://traitlets.readthedocs.io/en/stable/) tagged with `sync=True` to automatically synchronize their values between frontend and backend. You are free to add variables and properties that don't use traitlets if you don't need them to be synchronized.

```py
from ipywidgets import DOMWidget
from traitlets import Unicode

class MooWidget(DOMWidget):
    _view_name = Unicode('MooViewer').tag(sync=True)
    _model_name = Unicode('MooViewerModel').tag(sync=True)
    _view_module = Unicode('aispace2').tag(sync=True)
    _model_module = Unicode('aispace2').tag(sync=True)
    _view_module_version = Unicode('^0.1.0').tag(sync=True)
    _model_module_version = Unicode('^0.1.0').tag(sync=True)

    def __init__(self):
        super().__init__() # Make sure you call super!

```

All of these class variables, like `_view_name` and `_model_name`, are used by Jupyter to set up internal machinery.

## TypeScript
Now, we'll create a corresponding model in the "frontend" that Jupyter will connect with our `MooWidget`. Later on, we'll see how we can access synchronized variables, and how messages can be sent between them in either direction.

### `js/src/MooViewerModel.ts`

```ts
import * as widgets from "jupyter-js-widgets";

export default class MooViewerModel extends widgets.DOMWidgetModel {
    public defaults() {
        return {
            ...super.defaults(),
            _model_module: "aispace2",
            _model_module_version: "0.1.0",
            _model_name: "MooViewerModel",
            _view_module: "aispace2",
            _view_module_version: "0.1.0",
            _view_name: "MooViewer",
        };
    }

    public initialize(attrs: any, opts: any) {
        super.initialize(attrs, opts);
    }
}

```

All of these variable names and values are the same as they are in `MooWidget`, just without the need for traitlets.

### `js/src/MooViewer.ts`

Now we will work on our view, which is ultimately what draws to the screen. `DOMWidgetView` is actually a [Backbone View](http://backbonejs.org/#View), so the available methods you can override are from there. (Similarly, `DOMWidgetModel` is a [Backbone Model](http://backbonejs.org/#Model)).

```js
import * as widgets from "jupyter-js-widgets";
import MooViewerModel from "./MooViewerModel";

export default class MooViewer extends widgets.DOMWidgetView {
    public model: MooViewerModel;

    public initialize(opts: any) {
        super.initialize(opts);
    }

    public render() {
        this.$el.html("Moo");
    }
}

```

## Exporting

There's one more thing we have to do: export these classes so they become available. At runtime, Jupyter will attempt to `require()` the exported objects with name `_model_name` and `_view_name`, so if we don't export them, you will get an error that the model/view are not found!

In `js/src/index.ts`, add the new entries:

```ts
...
import MooViewer from "./MooViewer";
import MooViewerModel from "./MooViewerModel";

// Export widget models and views, and the npm package version number.
module.exports = {
    ...,
    MooViewer, // Shorthand for MooViewer: MooViewer. The exported name must match _view_name!
    MooViewerModel,
    ...
};
```

## Result

That was quite a bit of boilerplate, but all Jupyter widgets follow the same pattern: define a Python class inheriting from `DOMWidget`, specify some class properties, create a model and view in Typescript, then export them for Jupyter to find. (Re)start Jupyter, recompile the front-end and create a new notebook. This gives us what we wanted:

![First Jupyter widget displaying 'Moo'](images/moo-jupyter-widget-1.png)

# Adding and Synchronizing State: Python variables to JavaScript

Let's say in addition to displaying "Moo", we want to store a variable representing the number of times "Moo" should be repeated. For example, if we wrote

```py
from aispace2.moowidget import MooWidget
m = MooWidget()
m.moo_multiplier = 5
m
```

we should see "MooMooMooMooMoo". Note how we have to put the instance on the last line for it to be displayed. We could also use `display(m)` after initialization in the cell to display it.

To do this, we need to synchronize the value of `moo_multiplier` to our front-end, which would then use it to update what is being displayed.

## `aispace2/moowidget.py`

We will add a class variable to represent `moo_multiplier`:

```py
from traitlets import Unicode, Float

class MooWidget(DOMWidget):
    # ... _view_module and things
    moo_multiplier = Float(1).tag(sync=True)
```

As we mentioned before, by using traitlets and adding `sync=True`, our value will automatically become available to our frontend. The value `1` represents the initial default value. See [here](http://traitlets.readthedocs.io/en/stable/trait_types.html) for a list of all available traitlet types.

## `js/src/MooViewerModel.ts`

Now we also add our new variable to the `defaults` section, and add a getter to retrieve it. Using the getter isn't strictly necessary, but provides us with type information. To access the class properties we defined, we use `this.get(var_name)`. 

```ts
export default class MooViewerModel extends widgets.DOMWidgetModel {
    public defaults() {
        return {
            // ... from before,
            moo_multiplier: 1
        };
    }

    get mooMultiplier(): number {
        return this.get('moo_multiplier');
    }
}
```

## `js/src/MooViewer.ts`

Back in our view, the variable is accessible directly from our model:

```ts
export default class MooViewer extends widgets.DOMWidgetView {
    ...
    public render() {
        this.$el.html("Moo".repeat(this.model.mooMultiplier));
    }
}
```

## Result
![Jupyter widget displaying 'Moo' five times](images/moo-jupyter-widget-2.png)

# JavaScript → Python Communication

Jupyter widgets all have a [`Comm`](http://jupyter-notebook.readthedocs.io/en/latest/comms.html) that allows exchanging arbitrary messages to and from the backend (in Python) and the frontend (in TypeScript). We'll start by seeing how to implement a button on the frontend that, when clicked, sends a message to the backend, which increments `moo_multiplier`.

## `aispace2/moo_widget.py`

A `Comm` is already available by default because we inherited from `DOMWidget`: all we have to do is listen for it.

```py
class MooWidget(DOMWidget):
    def __init__(self):
        super().__init__()
        self.on_msg(self._handle_custom_msgs)

    def _handle_custom_msgs(self, _, content, buffers):
        if content.get('event', '') == 'click:button':
            self.moo_multiplier += 1
```

This expects a message with a payload `{event: string}`.

## `js/src/MooViewer.ts`

All we need to do now is update our template and send a message. This will get received and processed by `_handle_custom_msgs` that we defined above.

```ts
export default class MooViewer extends widgets.DOMWidgetView {
    ...
    public initialize(opts: any) {
        super.initialize(opts);
        // Whenever a traitlet with sync=True changes, it will emit a message "change:var_name".
        this.model.on("change:moo_multiplier", () => {
          this.render();
        });
    }
    
    public events() {
        return {
            'click #moo-button': () => this.send({event: 'click:button'})
        };
    }
    
    public render() {
        const mooRepeating = "Moo".repeat(this.model.mooMultiplier);
        this.$el.html(`${mooRepeating} <button id='moo-button'>More Moo</button>`);
    }
}
```

## Result

![Jupyter widget displaying more 'Moo's when clicked](images/moo-jupyter-widget-3.gif)

# Python → JavaScript Communication

We can go the other way as well. There is no need for this in `MooWidget`, so our backend will simply reply whenever it receives a message. Much like before, we set up a listener and send messages to it.

## `js/src/MooViewerModel.ts`

Messages sent from Python come to our model. However, it is generally easier to deal with messages in the view instead, because there we can re-render the view. It should be noted that while every backend instance of a Jupyter widget has one corresponding frontend model, there can be many frontend views all sharing that one model (this would be the case if the user chooses to display one instance of an object many times across different cells). What this means is that we can't register the listener whenever a view is created, or we would have duplicate listeners and therefore messages.

Instead, we simply forward the message object. The model can listen for custom messages under the name `"msg:custom"`.

```ts
export default class MooViewerModel extends widgets.DOMWidgetModel {
  public initialize(attrs: any, opts: any) {
    super.initialize(attrs, opts);

    // Forward message to views
    this.listenTo(this, "msg:custom", (msg: object) => {
      // We don't register a listener for Python messages (which go to the model) in the view,
      // because each new view would attach a new listener.
      // Instead, we register it once here, and broadcast it to views.
      this.trigger("view:msg", msg);
    });
  }
}
```

## `js/src/MooViewer.ts`

With the message forwarded, we can listen for them in our views. Here we are expecting the server to send a message of the form `{action: string}`.

```ts
export default class MooViewer extends widgets.DOMWidgetView {
  public initialize(opts: any) {
    super.initialize(opts);
    ...
    this.listenTo(this.model, "view:msg", (msg: object) => {
        if (msg.action === 'server-moo') {
          console.log(`The server said "${msg.reply}"!`);
        }
    });
}
```

## `aispace2/moo_viewer.py`

Now all we have to do is send a message.

```py
class MooWidget(DOMWidget):
    def __init__(self):
        super().__init__()
        self.on_msg(self._handle_custom_msgs)

    def _handle_custom_msgs(self, _, content, buffers):
        if content.get('event', '') == 'click:button':
            self.moo_multiplier += 1
            self.send({ 'action': 'server-moo', 'reply': 'Moo!' }) # Added
```

## Result
![Console displaying 'Moo's when clicked](images/moo-jupyter-widget-4.gif)

# Setting synchronized variables from the frontend

Our above example of sending a message to update the value of `moo_multiplier` is a bit contrived: we don't need to send a message to update the value of any traitlet we've tagged with `sync=True`. We can instead just update it directly from the frontend! Messages are still useful though if we want to trigger an arbitrary function call in Python, for example, or update internal variables that aren't synchronized.

## `js/src/MooViewerModel.ts`

First, we'll add a setter that sets `moo_multiplier`. Once again, this is optional and just provides us with type information. In general, we can set a variable using `set(var_name, value)`.

```ts
export default class MooViewerModel extends widgets.DOMWidgetModel {
    public defaults() {
        return {
            // ... from before,
            moo_multiplier: 1
        };
    }

    get mooMultiplier(): number {
        return this.get('moo_multiplier');
    }

    set mooMultiplier(val: number) {
        this.set('moo_multiplier', val);
    }
}
```

## `aispace2/moowidget.py`

If we want to be alerted of the changes in values on the Python side, we register an observer:

```py
from traitlets import observe
class MooWidget(DOMWidget):
    @observe('moo_multiplier')
    def on_moo_multiplier_changed(self, change):
        print('changed from', change['old'], 'to', change['new'])
```

Now whenever `moo_multiplier` is changed, we will see printed output.

### `js/src/MooViewer.ts`

Finally, we'll update the value of `moo_multiplier` in the frontend:

```ts
export default class MooViewer extends widgets.DOMWidgetView {
    ...
    public events() {
        return {
            'click #moo-button': () => {
                this.model.mooMultiplier += 1;
                this.touch();
            }
        };
    }
    ...
}
```

It's easy to forget calling `touch()` on the view, but it is required to alert Jupyter to synchronize things.

## Result
![Output displaying new value of moo multiplier](images/moo-jupyter-widget-5.gif)

# Closing Words

You've done it! You've created a Jupyter widget that can display HTML on the screen, synchronize values of variables, and send messages to and fro. With these building blocks, you are ready to create complex, interactive Jupyter widgets like those found in this project.

One last thing that you need to know: synchronization and message sending happen _asynchronously_. This means that you can't assume setting a value in the backend will make it immediately available to the frontend. Instead, you need to wait for the `change:var` message in JavaScript or the `@observe` function in Python to be called before acting upon a changed value.