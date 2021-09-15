# PolicyKit Integration #
## Introduction ##
polkit (the former policykit project) is a freedesktop.org project that provides an authentication and authorization service to an application. From this integrator's perspective, it appears to be a fairly complex subsystem with marginal documentation. Between local and remote execution scenarios, there are a number of variables: Filesystem permissions, X11 configuration (forwarding and authentication), and polkit configuration, and finally shell session environment.

What is known:
* A background daemon, polkitd is the ultimate arbiter for allowing/denying operations.
* A DBus resident authentication service agent works to provide independent user authentication. I believe there are other IPC channels available for communicating with the polkitd however the vast majority of resources leverage the DBus. 
* pkexec manipulates the runtime environment for security's sake. This includes the DISPLAY and XAUTHORITY env vars, consequently executing GUI applications over ssh sessions (even those started with the -X and -Y) can require creative configurations.

Of course, I'm not particularly happy to see in the manpage for pkexec that GUI applications running over ssh are not supported out of the box. I will continue to scour the manpages for a magic option to automagically handle X11 forwarding and authentication, or the resources that can provide the guidance to enable the basic ssh session usecase:

>        The environment that PROGRAM will run it, will be set to a minimal
>        known and safe environment in order to avoid injecting code through
>        LD_LIBRARY_PATH or similar mechanisms. In addition the PKEXEC_UID
>        environment variable is set to the user id of the process invoking
>        pkexec. As a result, pkexec will not by default allow you to run X11
>        applications as another user since the $DISPLAY and $XAUTHORITY
>        environment variables are not set. These two variables will be retained
>        if the org.freedesktop.policykit.exec.allow_gui annotation on an action
>        is set to a nonempty value; this is discouraged, though, and should
>        only be used for legacy programs.

<TPArchmbault's opinion> And as in the freedesktop.org tradition of ambiguous and nebulous documentation, what constitutes a legacy program and associated constraints is up for discussion. Typically it's all documented somewhere... Somewhere<\opinion> I'm going to attempt to reset the DISPLAY and add X11 cookie handling as described here:

https://www.thegeekdiary.com/how-to-set-x11-forwarding-export-remote-display-for-users-who-switch-accounts-using-sudo/

Up to this point, I have attempted to add an action config file with the above-mentioned  org.freedesktop.policykit.exec.allow_gui annotation set to yes/true w/o success.

## Prototyping and Observations ##
On a Fedora 34 x86_64 VM w/o an active fapolicy-policy development environment, fapolicy-analyzer was installed via dnf using the 0.2 release rpm from https://github.com/ctc-oss/fapolicy-analyzer/. The as shipped, installed executable /usr/sbin/fapolicy-analyzer is a wrapper script:

>
> #!/usr/bin/bash
> 
> python3 -m fapolicy_analyzer.ui
>

This script was edited in-place, modifying the polkit commands, environment variables, the invoked program, and executed in a number of local and remote scenarios:
### As shipped, /usr/sbin/fapolicy-analyzer wrapper script ###
First tests will establish baseline, for both in group and out of group access. Bottom line: Remote X11 forwarding for the tool doesn't appear to be working, although it does work when xeyes is substituted in for the tool.
#### The shipped script w/the user **not** in the fapolicyd group ####
This configuration represents the normal user scenario (where the user does not have filesystem permission to access the fapolicyd database at /usr/lib/fapolicyd/)
* Local: GUI appeared as expected, however the fapolicyd database could not be accessed as expected:

> `
> WARN: fapolicyd trust db was not found
>`

* ssh -X from VM host: Application executed correctly but on remote display, i.e. DISPLAY was not forwarded. As above, and as expected the fapolicyd database could not be accessed with the same WARN message.

#### The shipped script w/the user in the fapolicyd group ####
This configuration (the user has filesystem permission to access the fapolicyd database at /usr/lib/fapolicyd/) was to eliminate the filesystem permissions.
* Local: Good, works as expected.
* ssh -X from VM host: Application executed correctly but on remote display, i.e. DISPLAY was not forwarded.
  * In a related test: Swapped out the python3 -m fapolicy-analyzer.ui command for xeyes. Both local and remote ssh invocations ran correctly and as expected, consequently basic X11 forwarding via ssh -X is assumed good.
 
### Adding polkit's pkexec and pkttyagent ###
This will be done incrementally with both a pure text based executable and the simple gui utility, xeyes. Note: During this testing, the pkttyagent service was manually terminated between test runs. The executable file /usr/sbin/fapolicy-analyzer was edited in place as follows:

#### Using pkexec to invoke a simple text based application ####

> `
> pkttyagent --process $$ & pkexec --disable-internal-agent /usr/bin/echo "Another freedesktop.org delivery of quality software."
> `

Both local and remote ssh invocations worked correctly and as expected.

#### Using pkexec to invoke a simple GUI application ####

> `
> pkttyagent --process $$ & pkexec --disable-internal-agent /usr/bin/xeyes
> `

After successful authentication, both local and remote ssh executions responded with:

> 
> $ fapolicy-analyzer  
> ==== AUTHENTICATING FOR org.freedesktop.policykit.exec ====  
> Authentication is needed to run '/usr/bin/xeyes' as the super user  
> Authenticating as: Thomas Archambault (toma)  
> Password:   
> ==== AUTHENTICATION COMPLETE ====  
> Error: Can't open display:   
> $  
>  

#### Using pkexec to invoke a simple GUI application with the DISPLAY and XAUTH env variables ####
Here the contents of /usr/sbin/fapolicy-analyzer is modified to:

> `
> pkttyagent --process $$ & pkexec  --disable-internal-agent env DISPLAY=$DISPLAY XAUTHORITY=$XAUTHORITY xeyes
> `

The local run was successful. 

The remote ssh run however resulted in X11 configuration issues:

> 
> $ fapolicy-analyzer  
> ==== AUTHENTICATING FOR org.freedesktop.policykit.exec ====  
> Authentication is needed to run '/usr/bin/env' as the super user  
> Authenticating as: Thomas Archambault (toma)  
> Password:  
> ==== AUTHENTICATION COMPLETE ====  
> X11 connection rejected because of wrong authentication.  
> Error: Can't open display: localhost:10.0  
> $  
> 