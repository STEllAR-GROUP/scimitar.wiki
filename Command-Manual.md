# Offline Mode

## Attaching to processes

### Manual

* `attach [<host>:]<pid>[ [<host>:]<pid>...]` Attach to the provided processes on their respective hosts

### Jobs

* `jobs` List active user jobs
* `job[ <job_id | auto>[ <app>]]` Find active job <job_id> and attach to its processes on respective hosts

### Debugging on remote machines

* `hop <host>` Add a hop to the connection
* `unhop` Remove the last hop from the connection
* `hops` Display all hops

### Quit

* `quit` Exit

# Debugging Mode

## Localities

* `ls` Display all processes
* `switch <session_id>` Switch the current session to <session_id> 

# Exit

* `end` End current debugging session
* `quit` Exit

## GDB Commands

* Any other commands will be directly processed by GDB
