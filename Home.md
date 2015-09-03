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

In order to run jobs, you have to put the commands in what is called a "shell script". Create a shell script called myFirstShellScript.sh with the following contents:

	#!/bin/sh
	#this line is a comment; it is ignored during execution
	#you can put any commands that you would normally type into the command line in here.
	#for example, this shell script just creates a directory
	touch thisFileCreatedFromShellScript.txt

The `#!/bin/sh` at the beginning tells the operating system what software to use to interpret the script (in this case, it uses the program located at /bin/sh). Don't worry if you don't understand; just make sure your scripts begin with it.

Once you have created the script, make it executable with `chmod a+x myFirstShellScript.sh`. Then, run it with `./myFirstShellScript`. Enter `ls`. You should find that "thisFileCreatedFromShellScript.txt" was created.

Shell scripts can also accept arguments (a fancy word for extra commands/options that you pass to the shell script). $1 $2 $3 ... refer to the first, second, third etc. arguments passed into the shell script. Create another shell script called myFirstShellScriptWithArguments.sh with the following contents:

	#!/bin/sh
	touch $1
	mkdir $2

Once again, make it executable using `chmod a+x myFirstShellScriptWithArguments.sh`. Now run `./myFirstShellScriptWithArguments.sh customFileName.txt customDirectoryName`. Enter `ls`. You should find that the file "customFileName.txt" and the directory "customDirectoryName" were created.

This was just an example, but hopefully you can see the potential power of using scripts like these to launch complicated bioinformatics processing jobs.

Once you have a shell script that contains the commands, you can submit it to the SGE using the `qsub` command. The general format looks something like this: `qsub [-flags -flags -flags] path/To/Shell/Script.sh`. The various flags specify options about how the job submission will work. Here is a list of some relevant flags:  

`-V` : pass all environment variables to the job (environment variables are like settings specific to your login session; you often want to pass these settings to the job so that the commands will behave the same way they do when you type them into your login session).  
`-cwd` : Execute the job in the current working directory (you also usually want this option set)  
`-wd [dir]`  : Set working directory for this job (don't use this if you've specified `-cwd`)  
`-w e` : verify options and abort if there is an error  
`-N [jobname]` : name of the job  
`-m ea` : send an email when the job ends or aborts  
`-M emailAddress@stanford.edu` : whom to email  
`-o [output_logfile]`: specifies the file to write the output that would (in the absence of qsub) would be printed to the screen (technically "stdout" or "standard output")  
`-e [error_logfile]`: specifies the file to write error messages to (in the absence of qsub, these would also be printed to the screen; technically "stderr" or "standard error")  
`-q [queue]` : set the queue (we won't use this one but it may be useful on scg3)  
`-l h_vmem=[size]` : specify the amount of memory required in [size] (e.g. 3G or 3500M)  
`-l h_rt=[hh:mm:ss]` : specify the maximum run time (hours, minutes and seconds)  
`-pe shm [n_processors]` : run a job that uses parallelisation using pthreads or other shared-memory API  
`-b y` : allow direct command or binary file instead of a text script  

An template qsub command might look something like this:  

    qsub -V -w e  -q training-camp -A training-camp -N [job_name] -l h_vmem=[memory] -l h_rt=[time] -pe shm [n_processors] -o [outputlogfile] -e [errorlogfile] [pathtoScript] [arg1] [arg2]

You can also set some commonly used flags in the shell script itself. Here is a template shell script:

	#!/bin/sh
	#$ -V
	#$ -N jobname
	#$ -m ea
	#$ -M youremail@stanford.edu
	#$ -cwd
	#$ -o /path/to/jobname.stdout
	#$ -e /path/to/jobname.stderr
	#$ -w e
	[your job commands go here]

In general, it is best to use absolute paths in shell scripts submitted through qsub. You never know when relative paths will get you in trouble, even when using `-cwd`.