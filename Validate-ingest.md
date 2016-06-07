Start rabbitmq-server and validate that the service is running

    $ service rabbitmq-server start
    $ rabbitmqctl list_queues

Validate that nfdump is properly installed.

    $ nfdump –V
    nfdump: Version: 1.6.12 $Date: 2014-04-02 20:08:48 +0200 (Wed, 02 Apr 2014)

Validate that tshark is properly installed.

    $ tshark –v

Start the ingest framework, and validate that is running.

    $ cd ..
    $ ./start_ingest.sh flow 3
you should see a message stating for example:
`Background ingest process is running: OniIngest_dns_17_49_34`
`To rejoin the session use: screen -x OniIngest_dns_17_49_34`
`To switch between workers and master use: crtl a + shift "`

To list all screen sessions:
`    $ screen –ls`

Attach to the desired screen session by specifying the name after the -x parameter,
or by only specifying `screen -x` if no other screen sessions are active
    `$ screen –x OniIngest_”ingest type”_”%H_%M_%S”`

to detach from screen use ctl+a then d
or to close the screen sessions use ctrl+c from each screen panel