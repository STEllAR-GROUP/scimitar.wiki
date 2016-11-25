# Offline Mode

* `chain <host>` Add a hop to the connection
* `pop` Remove the last hop from the connection
* `hops` Display all hops
* `job` Find the only active job and attach to its processes on respective hosts
* `job <job_id>` Find active job <job_id> and attach to its processes on respective hosts
* `attach [<host>:]<pid>[ [<host>:]<pid>...]` Attach to the provided processes on their respective hosts
* `quit` Exit

# Debugging Mode

* `ls` Display all processes
* `switch <session_id>` Switch the current session to <session_id> 
* `quit` Exit
* Any other commands will be processed by GDB
