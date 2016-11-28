# Offline Mode

## Attaching to processes

### Manual

* `attach [<host>:]<pid>[ [<host>:]<pid>...]` Attach to the provided processes on their respective hosts

### Jobs

* `jobs` List active user jobs
* `job[ <job_id | auto>[ <app>]]` Find active job <job_id> and attach to its processes on respective hosts

### Debugging on remote machines

* `hop[ <host>]` Add a hop to the connection. Displays the sequence of hops if called without arguments
* `unhop` Remove the last hop from the connection

### Quit

* `quit` Exit

# Debugging Mode

## Localities

* `ls` Display all processes
* `select all | none | <session id>[ <session id>[ ...]]` Command from now on will only affect the provided sessions.
* `history[ <index:1>]` Display the results for currently selected sessions at the provided index

## Exit

* `end` End current debugging session
* `quit` Exit

## GDB Commands

* Any other commands will be directly processed by GDB
