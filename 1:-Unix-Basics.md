#Welcome to the genetics training camp 2015 wiki!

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

`touch [filename]` : create a file  
Type `touch simpleFile.txt` and press enter. Enter `ls`. You should see the file you just created.

`nano [filename]` : open a basic text editor  
Type `nano simpleFile.txt` and press enter. Type something random that is several lines long, press `Ctrl+X` to exit (say "Yes" when asked if you want to save the changes).

`cp [originalFileName] [newFileName]` : copy files.  
Enter `cp simpleFile.txt testDirectory/newSimpleFileName.txt`. This will copy the contents of simpleFile.txt to a new file in testDirectory named newSimpleFileName.txt. If you had just specified `cp simpleFile.txt testDirectory`, then the new file would have been given the same name as the original file.  
If you want to copy directories, you need the `-r` flag (`-r` stands for "recursive"). To make a copy of testDirectory named newTestDirectory, use `cp -r testDirectory newTestDirectory`. The `-v` flag will provide more verbose information about the copy.  

**Handy shortcuts**  
`.` : refers to the present directory  
`..` : refers to directory one level up  
`~` : refers to your home directory - in this case, `/tc2015/[yourUsername]`  
Tab : used to autocomplete file paths or names  
`Ctrl+a` : go to the beginning of the command line  
`Ctrl+e` : go to the end of the command line (totes obvi amirite?)  

**A note on relative vs. absolute paths**  

The full or "absolute" path of testDirectory was `/tc2015/[yourUsername]/testDirectory`. However, when your working directory was `/tc2015/[yourUsername]` and you said `cd testDirectory`, the shell knew you were referring to `/tc2015/[yourUsername]/testDirectory`. In this case, `testDirectory` is a *relative path* - that is, it was specified in relation to your present directory of `/tc2015/[yourUsername]`. If you had instead been in `/tc2015/` and had said `cd testDirectory`, you would have gotten a "directory not found" error.

In case it isn't clear, you can always specify absolute paths to commands like `cd` and `ls`. Absolute paths all begin with a '/' since they must be specified relative to the root. Try `ls /tc2015` to see the list of all your colleagues' user directories!

**Copy files to/from a server and your computer**  

On windows, use Winscp https://winscp.net/eng/download.php  

On a unix machine, to copy a file from the server to your computer, open up a terminal and enter  
`scp [username]@[server].stanford.edu:/absolute/path/to/file .`  
The `.` at the end is a shortcut to specify your present directory on your computer. Note that if you want to copy a directory, you must use  
`scp -r [username]@[server].stanford.edu:/absolute/path/to/directory .`  
for a recursive copy.  

To copy a file from your computer to the server, use:  
scp -r path/to/file/on/your/computer [username]@[server].stanford.edu:/absolute/path/of/file/on/server  


**Other commands**  

`mkdir -p [directoryNameWithSubdirectories]`: make all directories found in the path specified in [directoryNameWithSubdirectories]. For instance, `mkdir -p dir/subdir/subsubdir` will create the directories dir, dir/subdir and dir/subdir/subsubdir      
`ls [directory]` : list the contents of a directory   
`dir [directory]`: list the contents of a directory with additional information      
`cd -` : change to your last directory        
`pushd [targetDirectory]` : change directory, and use popd later to return to directory you were previously on  
`cat [filename]` : print out the contents of a file  
`head -[number] [filename]` : print out the first [number] lines of a file  
`tail -[number] [filename]` : print out the last [number] lines of a file

Ctlr+R - reverse history search

**Environment variables**

Environment variables are like settings that pertain to your particular login session. A lot of environment variables will be set for you because your shell will automatically run a file like `~/.bashrc` whenever you log in (remember `~` is a shortcut for your home directory). Several bioinformatics software packages will require you to set certain environment variables when you install them. To see the value of an environment variable, use `echo $VARIABLE_NAME`. For example, `echo $PATH` will show you the value of the `PATH` environment variable (`PATH` tells the shell where to look when searching for the software corresponding to a particular command). Environment variables will come up more in subsequent parts of this tutorial.

**Text editors**   

In this training camp, you will be writing your own code while at the command line. This is possible with text editors (I think of them as Microsoft Word for working in Unix)  - one example is nano described above. Other popular ones include emacs and vim.

###More resources:  
I highly recommend going through the basic tutorial linked to at the top. It's what I (avanti) used to get started. http://www.ee.surrey.ac.uk/Teaching/Unix/  
Another resource geared towards bioinformatics: http://manuals.bioinformatics.ucr.edu/home/linux‐basics
Reference for commonly useful commands: https://sites.google.com/site/anshulkundaje/inotes/programming/shell-scripts
Learning shell programming: http://www.learnshell.org/
Debugging shell scripts: http://www.shellcheck.net/