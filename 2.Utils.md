### mkdif
Creates folder if it does not exist yet

### split_path
Same as os.path.split but avoids issues with trailing slash.
e.g.
```
In [1]: os.path.split("a/b/c/")
Out [1]: ('a/b/c', '')
In [2]: split_path("a/b/c/")
Out [2]: ('a/b', 'c')
```
###  load_js(fname)
loads a json file "fname"

### dump_js(obj,fname)
dumps obj into json file "fname"

### deal_with_type(obj, condition=False, to=None)
Condition should be a type one wants to deal with, and to should be a function to perform if the condition is verified.
e.g.
```
In [1]: deal_with_type(("a","b"),condition=tuple,to=list)
Out [1]: ["a","b"]
In [2]: deal_with_type("example",condition=str,to= lambda x: [x])
Out [2]: ["example"]
In [3]: deal_with_type("counterexample",condition=tuple,to=list)
Out [3]: "counterexample"
```
For NoneType you can use None directly.

### rq_in_keys(d, q, nvals=1)
Checks if the raw quantity q is present in d and has at least nvals values.

### cq_in_keys(d,q, states=False, state=False)  # TODO: update
Checks if the complex quantity q is present in d. If states=n, checks if present up to state n. If state=n, checks only for state n.

### setupLogger(to_console=True, to_log=False, logname="CCDatabase.log", printlevel=10)
Sets up the logger avoiding multiple handlers. Never add handlers directly!
to_console and to_log determine writing to screen and to file, logname the log's filename , printlevel can be 10,20,30,40,50 (acessible also via logging.DEBUG, logging.INFO, logging.WARNING, logging.ERROR, logging.CRITICAL)
