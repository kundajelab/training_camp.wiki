#Welcome to the genetics training camp 2015 wiki!

##Day 0
We'll start by going through some basic unix commands. "Unix" is a term for a family of operating systems (just like "Windows"). The Mac operating systems (OSX) are part of the Unix family. You will also hear the term "Linux" a lot - linux refers to series of operating systems that are also part of the Unix family. Unix operating systems are very popular for running servers. However, while you may be used to interacting with your laptop using a graphical interface, these servers do not support graphical interfaces (as graphical interfaces are a LOT of work to build and are less flexible). Instead, you need to interact with them through the command line. Don't worry, it's easy once you get the hang of it, and it looks really cool to people who don't know what you are doing!

**Logging into the cluster**

First, you should log into a unix machine so you all have a unix shell to work with. (The "shell" is just a word for the software that interprets your text-based commands; when you log in to the server, you will automatically start interacting with the machine through what is called the bash shell).

Mac/Unix users:  
open up Terminal, then type in:  
`ssh [yourSUNETid]@wotan.stanford.edu`  
for example: `ssh avanti@wotan.stanford.edu`  
You will be prompted for your SUNet password.
`ssh` stands for "secure shell". Essentially, you are starting a shell that connects to the server whose address is given by wotan.stanford.edu.
Tip: you can also use `ssh [yourSUNETid]@wotan.stanford.edu -o ServerAliveInterval=60`. The ServerAliveInterval piece will prevent a logout due to inactivity.

Windows users:  
Download putty (http://the.earth.li/~sgtatham/putty/latest/x86/putty-0.63-installer.exe), and type in wotan.stanford.edu as the machine you want to log into. You will be prompted for your SUNet password. None of the TAs have windows machines so we unfortunately can't flesh this part out in more detail, but summon us if you get stuck.

`wotan.stanford.edu` is a server that is administered by the kundaje lab (a server is just a machine that "serves" users who log into it in order to run commands). Note that most labs do their work on the `scg3.stanford.edu` server, which is a shared computing cluster. After this training camp, DO NOT keep using wotan! Talk to your PI about which server your lab uses. However, the key elements are the same regardless of whether you are on scg3 or wotan.

If you are logging in from off-campus, you will need to run Stanford's VPN client on your computer to access scg3.  For more information regarding Stanford's VPN, go to vpn.stanford.edu and follow the instructions there.

**Unix commands**  
Here is a basic tutorial that you can use for a reference (http://www.ee.surrey.ac.uk/Teaching/Unix/). We will also walk through a few commands now.

Highly simplified overview of unix command formats: nameOfProgram [-options -and -flags] [input1 input2 ... etc].

`pwd` : gives your present working directory  
After logging into wotan, type "pwd" and press enter. You should find that the folder you are currently in is located at `/tc2015/[yourUsername]`. In unix systems, the first "/" refers to the "root". Think of it like C: in windows.

`mkdir [directoryName]` : make a directory  
Type in `mkdir testDirectory` and press enter. This creates the directory "testDirectory".

`ls`  
This lists the contents of the directory you are in. Type `ls` and press enter. You should see the directory you just created.
  
`cd [directoryName]` : change directory to directoryName.  
Type in `cd testDirectory` and press enter. Then type `pwd` and press enter. You should find that you have changed your present working directory to `/tc2015/[yourUsername]/testDirectory`.

`cd ..` : go up one directory  
Type in `cd ..` and press enter. Then enter `pwd`. You should be back in `/tc2015/[yourUsername]`. 

*A note on relative vs. absolute paths*  
The full or "absolute" path of testDirectory was `/tc2015/[yourUsername]/testDirectory`. However, when your working directory was `/tc2015/[yourUsername]` and you said `cd testDirectory`, the shell knew you were referring to `/tc2015/[yourUsername]/testDirectory`. In this case, `testDirectory` is a *relative path* - that is, it was specified in relation to your present directory of `/tc2015/[yourUsername]`. If you had instead been in `/tc2015/` and had said `cd testDirectory`, you would have gotten a "directory not found" error.

In case it isn't clear, you can always specify absolute paths to commands like `cd` and `ls`. Absolute paths all begin with a '/' since they must be specified relative to the root. Try `ls /tc2015` to see the list of all your colleagues' user directories!

Other commands:  
`mkdir -p [directoryNameWithSubdirectories]`: make all directories found in the path specified in [directoryNameWithSubdirectories]. For instance, `mkdir -p dir/subdir/subsubdir` will create the directories dir, dir/subdir and dir/subdir/subsubdir      
`ls [directory]` : list the contents of a directory   
`dir [directory]`: list the contents of a directory with additional information      
`cd -` : change to your last directory        
`pushd [targetDirectory]` : change directory, and use popd later to return to directory you were previously on  
`touch [filename]` : create a file  
`nano [filename]` : open a basic text editor  
`cp [originalFileName] [newFileName]` : copy files. The `-r` flag will specify a recursive copy for copying directories, and `-v` will provide more verbose information about the copy.

To copy files from a server onto your computer:  
On windows, use Winscp https://winscp.net/eng/download.php  
On a unix machine, open up a terminal and enter `scp [username]@[server].stanford.edu:/absolute/path/to/file .`
The `.` at the end is a shortcut to specify your present directory on your computer. Note that if you want to copy a directory, you must use `scp -r [username]@[server].stanford.edu:/absolute/path/to/directory .` for a recursive copy.

Ctlr+R - reverse history search

###More resources:  
Another resource geared towards bioinformatics: http://manuals.bioinformatics.ucr.edu/home/linux‐basics
Reference for commonly useful commands: https://sites.google.com/site/anshulkundaje/inotes/programming/shell-scripts
Learning shell programming: http://www.learnshell.org/
Debugging shell scripts: http://www.shellcheck.net/

##Day 1
When you log in, you will be in your home directory. Type `pwd` to see where this is located; it should be in `/tc2015/[your username]`.

###Submitting jobs on the SGE

When many users are trying to do data processing on a server and there are limited computing resources, how is the distribution of the computing resources handled? On wotan, scg3 and many if not most servers, this is handled using the Sun Grid Engine (abbreviated SGE). We will walk through an example. Here is a reference for using SGE from the scg3 website: https://web.stanford.edu/group/scgpm/cgi-bin/informatics/wiki/index.php/Using_Sun_Grid_Engine. Anshul also has a summary of key commands and options on his website: https://sites.google.com/site/anshulkundaje/inotes/programming/clustersubmit/sun-grid-engine

By default, jobs have a memory limit of 3.7GB (per slot; parallel processing jobs may use multiple slots) and jobs in the standard queue have a runtime limit of 6 hours (wallclock, not CPU time).

In order to run jobs, you have to put the commands in what is called a "shell script". The contents of a shell script look something like this:
	#!/bin/sh
	[commands to be executed go here]
The commands to be executed The `#!/bin/sh` at the beginning tells the operating system what software to use to run the shell.
Jobs are submitted to the SGE using the `qsub` command. The general format looks something like this: `qsub [-flags -flags -flags] pathToShellScript.sh.
	#!/bin/sh
	#$ -V
	#$ -N hello
	#$ -m ea
	#$ -M avanti@stanford.edu
	#$ -cwd
	#$ -o /Users/avantishrikumar/Research/av_scripts/logoViz/hello.stdout
	#$ -e /Users/avantishrikumar/Research/av_scripts/logoViz/hello.stderr
	[your job commands go here]