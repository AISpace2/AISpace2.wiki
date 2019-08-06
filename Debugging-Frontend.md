<details>
<summary><strong>Table of Contents</strong></summary>

- [Debugging Jupyter Cell Code](#debugging-jupyter-cell-code)
- [Debugging TypeScript and Vue](#debugging-typescript-and-vue)
</details>

# Debugging Jupyter Cell Code
### IPDB
To debug the code inside notebook, we suggest using [`ipdb`](https://github.com/gotcha/ipdb). You can install it by running the following command in the command line:

```sh 
pip install ipdb
```

To use it, execute `import ipdb` at the top of the notebook cell, then insert `ipdb.set_trace()` before the line you'd like to debug. A new line will appear that says `ipdb>.`  
To debug a variable simply type in the name of the variable and it'll print out what's currently being stored.

Here's an example of running the debugger:
![](http://www.blog.pythonlibrary.org/wp-content/uploads/2018/10/ipython_debugger.png)

### PDB
If you'd like having debugging options such as "step," "continue" or "step-into" you may also use [`pdb`](https://docs.python.org/3/library/pdb.html).  
A tutorial on debugging notebooks with PDB can be found [here](https://www.blog.pythonlibrary.org/2018/10/17/jupyter-notebook-debugging/).

# Debugging Typescript and Vue

We provide one way to debug the Typescript and Vue using Visual Studio Code Chrome Debugger here.

**Required:**
* Visual Studio Code
* VS Code Chrome Debugger
* Google Chrome

**Steps:**
1. Ensure the `mode` has been set to  `"development"` in `/js/webpack.labExtension.js`, and `devtool` has been set to `"inline-source-map"` or `"source-map"` in `/js/webpack.development.js`. After this is done you will have to open a terminal in the `js` folder and rebuild the front-end component of AISpace2 using commands `npm run update-lab-extension` and `jupyter labextension install`.

2. Open `AISpace2` directory in VS Code and ensure you have the debugger icon on the left menu (in the screenshot below it's the highlighted icon on the left panel that's shaped like a crossed out bug). You may also need VS Code Chrome Debugger which you can install by going to "extensions" and search "VS Code Chrome Debugger."
![](https://code.visualstudio.com/assets/docs/editor/debugging/debugging_hero.png)

3. Click the gear icon right to the drop down (in the above image the drop down is set to "Launch"). This should open a file called `launch.json` Paste the following into `launch.json`:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "chrome",
            "request": "launch",
            "name": "Remote debugging",
            "sourceMaps": true,
            "url": "JupyterLab URL",
            "webRoot": "${workspaceFolder}/js"
        }
    ]
}
```

Notes:
- `"webRoot"` should be set to the path to the directory where the `package.json` file is, which is the `${workspaceFolder}/js` folder, `${workspaceFolder}` just tells launch to use the folder currently open as the root directory. So you should open AISpace2 with VS code to make it the root directory.

4. Run JupyterLab.
- `"JupyterLab URL"` in the `launch.json` should be set to the specific URL given by JupyterLab. You must have JupyterLab running, then type the command `Jupyter notebook list` and this will print out something like the following:

```sh
Currently running servers:
http://localhost:8888/?token=fdfkelfjel233 :: PATH
```

You need to copy the URL (in the above example it's `http://localhost:8888/?token=fdfkelfjel233`) and paste it to replace `"JupyterLab URL"` inside of `launch.json`. If you have multiple servers running, make sure you choose the one for the JupyterLab you are currently running. You can first shutdown all other unrelated servers and then re-open the JupyterLab.

`jupyter notebook list` shows all the currently running Jupyter servers and the `token=` in the URL is a security parameter to ensure whoever is accessing it is allowed to. Pasting that link into `launch.json` gives VS Code Debugger permission to the Jupyter server.

5. Set the dropdown menu in the debugger to "Remote debugging," then click the green arrow to the left of it and Google Chrome should now open the currently running Jupyter server.

For more information on how to debug using VS Code Debugger, see [here](https://code.visualstudio.com/docs/editor/debugging).