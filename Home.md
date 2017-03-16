Welcome to the pdir2 wiki!

## REPL support
Other than default Python REPL, pdir2 support several popular REPLs in the Python world, including ipython, ptpython,   bpython. Among these REPLs, pdir2 behaves differently in **ptpython**.

Normally, when you type `pdir(obj)` in a REPL, `pdir(obj).__repr__` will be called and the string representation is returned. in ptpython, `pdir(obj)` does not return the string representation, instead, it first prints the string representation directly then returns `''`. To get the string representation, you should use the `repr_str` attribute. Example:

![](https://github.com/laike9m/pdir2/raw/master/images/repr_str.png)