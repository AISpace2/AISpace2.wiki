Let's say we want to add a new widget, called `MooWidget`. Note that the `_view_name` and `model_name` are only used internally by Jupyter; when the user wants to use our widget, they will create an instance of our _class_, i.e. `MooWidget()`.

# Python

```py
from ipywidgets import DOMWidget
from traitlets import Unicode

class MooWidget(DOMWidget):
    _view_name = Unicode('MooViewer').tag(sync=True)
    _model_name = Unicode('MooViewerModel').tag(sync=True)
    _view_module = Unicode('aispace').tag(sync=True)
    _model_module = Unicode('aispace').tag(sync=True)
    _view_module_version = Unicode('^0.1.0').tag(sync=True)
    _model_module_version = Unicode('^0.1.0').tag(sync=True)

    def __init__(self):
        super().__init__() # Make sure you call super!

```

# JavaScript
In order to sync our backend to our frontend, we create a corresponding model:

## `MooViewerModel.ts`

```ts
import * as widgets from "jupyter-js-widgets";

export default class MooViewerModel extends widgets.DOMWidgetModel {
    public defaults() {
        return {
            ...super.defaults(),
            _model_module: "aispace",
            _model_module_version: "0.1.0",
            _model_name: "MooViewerModel",
            _view_module: "aispace",
            _view_module_version: "0.1.0",
            _view_name: "MooViewer",
        };
    }

    public initialize(attrs: any, opts: any) {
        super.initialize(attrs, opts);
    }
}

```

Most importantly, `_view_name` and `_model_name` are the _same_ as the ones we declared in our backend.

## `MooViewer.ts`

Our view doesn't do anything too interesting, except inherit from `DOMWidgetView`.
```js
import * as widgets from "jupyter-js-widgets";
import MooViewerModel from "./MooViewerModel";

export default class MooViewer extends widgets.DOMWidgetView {
    public model: MooViewerModel;

    public initialize(opts: any) {
        super.initialize(opts);
    }

    public render() {
        this.$el.html("<h1>Moo</h1>");
    }
}

```

## Exporting

There's one more thing we have to do: export these classes so they become available. At runtime, Jupyter will attempt to `require()` our modules, so if we don't export them, you will get an error that the model/view are not found!

In `js/index.ts`, add the new entries:

```ts
...
import MooViewer from "./MooViewer";
import MooViewerModel from "./MooViewerModel";

// Export widget models and views, and the npm package version number.
module.exports = {
    ...,
    MooViewer,
    MooViewerModel,
    ...
};
```