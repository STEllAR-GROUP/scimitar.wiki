* The scripts are in the
  [tools](`https://github.com/parsa/scimitar/tree/master/tools`) directory.
* To import the printers:
    * If you know GDB is set up to perform auto-loading simply copy `auto-load` and
      `python` directories to the appropriate locations.
    * Alternatively, make sure the path to `auto-load` and `python` directories are included in your Python environment's `sys.path` (The Python installation being used by GDB).
        * One way to add directories to `sys.path` is by running `python sys.path.append('PATH_TO_DIR')` for each directories.
    * Run `python import scimitar_gdb` inside GDB
    * Commands that need to be run in GDB upon startup every time can be put in `.gdbrc` for convenience. e.g.:

```
python
sys.path.extend([
    '<path to scimitar-gdb directory>/auto-load',
    '<path to scimitar-gdb directory>/python',
])
import scimitar_gdb
end
```