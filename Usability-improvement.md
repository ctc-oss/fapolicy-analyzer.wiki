Having a GUI tool can facilitate some unique usability improvements for fapolicyd.

We will track some interesting ones here.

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

