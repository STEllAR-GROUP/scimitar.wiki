# Scimitar
## Ye Distributed Debugger

### Prerequisites
* Software:
  * Python 2.7
  * GDB 7.1
* Python Modules
  * pexpect

### Configuration
In order to prevent having to enter the debugging environment configurations
every time it is launched and save time Scimitar uses the file
`utils/config.py` to retrieve the configurations of a cluster. You may modify
and add to it to meet your needs.

### Running
* Schedule a job to run your application. Ensure mpirun starts.
* Run `scimitar.py` on your machine
* Start a session by `remote <host> <scheduler job id>`
* Once you're connected you can switch between localities by using the command
  `switch <locality id>`

## Commands
* local raw
* local <pid>[ <pid>...]
* local ls
* local ls <regex_pattern>
* remote <machine_name>
* remote <machine_name> <jobid>
* remote <machine_name> attach <app_name> <node:pid>[ <node:pid>...]