Before beginning the install, first identify the nodes that will participate in the solution.  For a normal install, this will include an edge (gateway) node, a node to host the UI (operational analytics), and one or more nodes to host the machine learning component.  You also need to identify a user account to run the solution with.  The recommended approach is to use a non-administrator account with access to HDFS, and either the same local account for all nodes or an account authenticated with Kerberos.

### _Configure User Accounts_
For each node that is part of the solution, create the solution user. This will also create the /home/<solution-user> directory.  Set the same password for each account.

    sudo adduser <solution-user>
    passwd <solution-user>      

For unattended execution of the ML pipeline, public key authentication will be required. Log on to the first ML node (usually the lowest-numbered node).  On the first ML node, create a private key for the solution user.  You will then need to copy those credentials to each node used for ML, starting with the first ML node.

    [soluser@node04] ssh-keygen -t rsa
    [soluser@node04] ssh-copy-id soluser@node04
    [soluser@node04] ssh-copy-id soluser@node05
    …..
    [soluser@node04] ssh-copy-id soluser@node15

The sample above assumes that the _**solution-user**_ is “soluser” and there are 12 nodes used for ML.  Now do the same for the UI node.

    [soluser@node04] ssh-copy-id soluser@node03
