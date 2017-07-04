# Scimitar
![Ye Distributed Debugger](https://raw.githubusercontent.com/wiki/STEllAR-GROUP/scimitar/assets/scimitar.png)

### Prerequisites
* Software:
  * Python 2.7
  * GDB 7.1
* Python Modules
  * pexpect
  * prompt_toolkit

### Configuration
In order to prevent having to enter the debugging environment configurations
every time it is launched and save time Scimitar uses the file
`config.py` to retrieve the configurations of clusters. You may modify
it to meet your needs.

### Running
* Make sure your application is running and mpirun has started.
* Run `scimitar` on your machine (`python -m scimitar`. If scimitar is not installed you can also run `PYTHONPATH=<PATH_TO_DOWNLOAD_LOCATION> python -m scimitar`)
* Start a session by `job <scheduler_job_id>`
* Once you're connected you can switch between localities by using the command
  `switch <session_id>`

> Scimitar is powered by:
>
> <img src="https://raw.githubusercontent.com/wiki/STEllAR-GROUP/scimitar/assets/python.png" alt="Python">
> <img src="https://raw.githubusercontent.com/wiki/STEllAR-GROUP/scimitar/assets/gdb/logo-touched.png" alt="GNU Debugger (GDB)">
