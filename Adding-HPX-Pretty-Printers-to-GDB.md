* The scripts are in the
  [`tools`] directory.
* To import the printers:
    * If you know GDB is set up to perform [auto-loading] simply copy [`auto-load`] and
      [`python`] directories to the appropriate locations.
    * Alternatively, make sure the path to [`auto-load`] and [`python`] directories are included in your Python environment's [`sys.path`]
        * Make sure you are adding the directories to the same [Python installation GDB is using][gdb-python].
        * One way to add directories to `sys.path` is by running `python sys.path.append('PATH_TO_DIR')` for each directories.
    * Run `python import scimitar_gdb` inside GDB

> ### Note:
> Commands that need to be run in GDB upon startup every time can be put in [`.gdbinit`] for convenience. e.g.:
> 
> ```
> python
> sys.path.extend([
>     '<path to scimitar-gdb directory>/auto-load',
>     '<path to scimitar-gdb directory>/python',
> ])
> import scimitar_gdb
> end
> ```

[auto-loading]: https://sourceware.org/gdb/current/onlinedocs/gdb/Auto_002dloading.html
[`tools`]: https://github.com/parsa/scimitar/tree/master/tools
[`.gdbinit`]: https://sourceware.org/gdb/onlinedocs/gdb/gdbinit-man.html
[`sys.path`]: https://docs.python.org/2/library/sys.html#sys.path
[gdb-python]: https://sourceware.org/gdb/onlinedocs/gdb/Python-Commands.html
[`auto-load`]: https://github.com/parsa/scimitar/tree/master/tools/scimitar-gdb/auto-load
[`python`]: https://github.com/parsa/scimitar/tree/master/tools/scimitar-gdb/python