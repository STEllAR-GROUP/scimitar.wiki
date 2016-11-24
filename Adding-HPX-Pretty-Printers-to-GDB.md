* The scripts are in the
  [tools](`https://github.com/parsa/scimitar/tree/master/tools`) directory.
* To import the printers:
    * If you know GDB is set up to perform auto-loading simply copy `auto-load` and
      `python` directories to the appropriate locations.
    * Alternatively, make sure the path to `auto-load` and `python` directories are included in your Python environment's `sys.path`
        * One option to add them to GDB Python's sys.path is running `python
          sys.path.append(`'<PATH_TO_DIR>'`)` for both directories.
    * Run `python import scimitar_gdb` inside GDB
    * You can also put the commands inside your `.gdbrc`

```
python
sys.path.extend([
    '<path to scimitar-gdb directory>/auto-load',
    '<path to scimitar-gdb directory>/python',
])
import scimitar_gdb
end
```