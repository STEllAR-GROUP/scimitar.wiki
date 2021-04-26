Scimitar operates based on SSH. It is possible to improve SSH performance using OpenSSH's control paths to reuse the existing SSH connections.

To do so, add the following lines to your machine's `~/.ssh/config`(the last line is optional):
```
ControlMaster auto
ControlPath ~/.ssh/tmp/controlPath_%h_%p_%r
ControlPersist 1h
```
