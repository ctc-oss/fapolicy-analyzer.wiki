We are looking for unique usability improvements we can add for users of fapolicyd via the GUI or extended tooling.


## Do you want to keep these changes dialog

It is possible, dont ask how we know, to write poor rules, break the trust database, or otherwise misconfigure fapolicyd in such a way that it locks the system requiring reboot or worse to fix it.  After doing this some number of times the team got to thinking it might be nice to have a way to rollback the settings.

How about a capability that acts like the tried and true video settings dialog

![](https://img.wonderhowto.com/img/original/80/28/63561589562263/0/635615895622638028.jpg)

### flow
1. Spawn a thread with a delay that will
    - stop fapolicyd service
    - rollback previous version of fapolicyd config
    - start fapolicyd service
2. Accepting the changes in UI cancels the thread

https://github.com/ctc-oss/fapolicy-analyzer/issues/13  
https://github.com/ctc-oss/fapolicy-analyzer/issues/50



## Initialize empty fapolicyd database

The fapolicyd trust database is created when it runs the first time.  In some cases, especially in testing scenarios, it is useful to start fapolicyd with a limited set of trust in the database.  In other instances, like when executing our GUI application, it's good to be able to create the database on demand perhaps before fapolicyd starts.


## Graphical recursive directory add

Adding hierarchical directories to the trust database via a graphical file tree selection mechanism allows for fast recursion to select the entries that should be added.  Filtering the tree view by file name and type would also be beneficial.


## Log analysis

Intelligent parsing and pattern recognition within log messages similar to a "clippy" capability that can point out errors or suggestions about trust or rules.

