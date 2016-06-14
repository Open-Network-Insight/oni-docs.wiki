On the edge server, copy the oni-ml.tar.gz to the /home/<solution-user>/ directory.  

    [soluser@edge-server]$ git clone --recursive https://github.com/Open-Network-Insight/oni-ml.git
    cd oni-ml/oni-lda-c/
    make clean

**Edit machinefile**.This file tells the MPI engine how many workers will be created and on which host.

    [soluser@edge-server]$ vim /oni-lda-c/machinefile

Modify the machine file to contain the exact same nodes that you used for the NODES environment variable, along with the number of workers.  The file will have the same format (watch the ‘:’):

    [soluser@edge-server]$ cat /oni-lda-c/machinefile 
    Host1:5
    Host2:5
    Host3:5
    Host4:5 
**Installing 1.0.1** You do not need to modify the source code for the number of workers.  The ml_ops.sh script should appear with the correct number of workers (here 20) in the example below:

    PROCESS_COUNT = 20

Now go to the build step.

**Installing 1.0** If you are using the same configuration (4 hosts, 5 workers per host), you may skip the next steps and build the algorithm code.  After updating the machine file, you will need to edit the file lda-estimate.c, lines 190-191 to match the number of hosts and the number of workers per host. Using the example above, the values would be look like:

    vi lda-estimate.c
    …
    int wkr = 4;
    int wproc = 5;
    …

You must also update the ml_ops.sh script with the total number of workers.  For 4 hosts and 5 workers, the script would appear as it does below.

    ….
    Time mpiexec –n 20

Build the algorithm code.

    cd oni-ml/oni-lda-c/
    [soluser@edge-server]$
    make

Copy the entire ml folder to the primary ML node, the node that will launch the mpiexec command and do the local processing.  For simplicity, this is often the lowest-numbered node in this role.  Log in to the primary ML node.

    [soluser@edge-server]$ scp –r ml node-04:/home/"soluser"/.
    [soluser@edge-server]$ ssh node-04
    [soluser@node-04]$cd /home/"soluser"/ml

The completed and configured ML pipeline needs to be copied to all the nodes.  The script install_ml.sh does this with the help of the NODES variable

    [soluser@node-04]$ ./install_ml.sh 











