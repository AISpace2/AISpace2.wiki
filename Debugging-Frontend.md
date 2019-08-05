<details>
<summary><strong>Table of Contents</strong></summary>

- [Debugging Jupyter Cell Code](#debugging-jupyter-cell-code)
- [Debugging TypeScript and Vue](#debugging-typescript-and-vue)
</details>

# Debugging Jupyter Cell Code
To debug the code inside notebook, we suggest using [`ipdb`](https://github.com/gotcha/ipdb). You can install it by running the following command in the command line:

```sh 
pip install ipdb
```

To use it, execute `import ipdb` at the top of the notebook cell, then insert `ipdb.set_trace()` before the line you'd like to debug. A new line will appear that says `ipdb>` and you can type the following commands below to debug.  
**Commands:**  
n : Go to the next line  
s : Step into the function currently selected  
c : Exit ipdb debugger  

To debug a variable simply type in the name of the variable and it'll print out what's currently being stored.

Here's an example of running the debugger:
![](http://www.blog.pythonlibrary.org/wp-content/uploads/2018/10/ipython_debugger.png)