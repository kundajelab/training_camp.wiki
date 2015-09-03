#Welcome to the genetics training camp 2015 wiki!

##Day 0
We'll start by going through some basic unix commands. Here is a basic tutorial that you can use for a reference (http://www.ee.surrey.ac.uk/Teaching/Unix/). For now, we will cover the following unix commands:

Highly simplified overview of unix command formats: nameOfProgram [-options -and -flags] [input1 input2 ... etc].

**Logging into the cluster**

First, you should log into a unix machine so you all have a unix shell to work with.  

Mac/Unix users: open up Terminal, then type in:  
`ssh [yourSUNETid]@cardinal.stanford.edu`  
for example: `ssh avanti@cardinal.stanford.edu`  
You will be prompted for your SUNet password.
Tip: you can also use `ssh [yourSUNETid]@cardinal.stanford.edu -o ServerAliveInterval=60`. The ServerAliveInterval piece will prevent a logout due to inactivity.

Windows users: download putty (http://the.earth.li/~sgtatham/putty/latest/x86/putty-0.63-installer.exe), type in cardinal.stanford.edu as the machine you want to log into. You will be prompted for your SUNet password. Summon a TA if you get stuck.

cardinal.stanford.edu is one of stanford's general-purpose machines and you should all have an account. Fun fact: the WWW folder controls what people see when they hit web.stanford.edu/~yourSUNetID

If you are logging in from off-campus, you will need to run Stanford's VPN client on your computer to access scg3.  For more information regarding Stanford's VPN, go to vpn.stanford.edu and follow the instructions there.

**Unix commands**

`pwd` : present working directory  
`mkdir [directoryName]` : make directory  
`mkdir -p [directoryNameWithSubdirectories]`: make all directories found in the path specified in [directoryNameWithSubdirectories]. For instance, `mkdir -p dir/subdir/subsubdir` will create the directories dir, dir/subdir and dir/subdir/subsubdir      
`ls [directory]` : list the contents of a directory   
`dir [directory]`: list the contents of a directory with additional information      
`cd [targetDirectory]` : change directory to [targetDirectory]          
`cd -` : change to your last directory        
pushd [targetDirectory] : change directory, and use popd later to return to directory you were previously on  
touch [filename] : create a file  
nano [filename] : open a basic text editor  
cp [originalFileName] [newFileName] : copy files. -r and -v "flags".

Ctlr+R - reverse history search

##Day 1


###More resources:  
Another resource geared towards bioinformatics: http://manuals.bioinformatics.ucr.edu/home/linux‐basics
Reference for commonly useful commands: https://sites.google.com/site/anshulkundaje/inotes/programming/shell-scripts
Learning shell programming: http://www.learnshell.org/
Debugging shell scripts: http://www.shellcheck.net/
