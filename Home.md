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
* `local`
* `local <job_id>`
* `local ls`
* `remote <host>`
* `remote <host> <job_id>`
* `remote <host> ls`
* `attach [<host>:]<pid>[ [<host>:]<pid>...]`
* `quit`
