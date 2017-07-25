To install a development version of the extension, run the following:

```sh
git clone https://github.com/aispace2/aispace2.git
cd aispace2
./server.sh
```

Note that `./server.sh` uses `pip3`. You may need to change it to use `pip` if that is not available.

This will install the extension locally and link it to Jupyter. You will only need to do this once.

# Development Workflow

1. Launch Jupyter: `jupyter notebook`
2. Recompile the frontend when changes happen: `cd js; npm run dev`

During development, you do not need to refresh the page or reinstall the Jupyter extension as a result of Python changes, but you will need to restart the kernel. For front-end changes to take effect, you will need to run Webpack and refresh the page. You may run npm run dev while inside the js/ folder to start a watcher that automatically recompiles your changes. You still need to provide the refresh, however.