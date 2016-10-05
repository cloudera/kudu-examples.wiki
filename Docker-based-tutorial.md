# NOTE: this page is out of date

The Docker image described below is no longer maintained. Please try the Kudu Quick Start VM instead: https://kudu.apache.org/docs/quickstart.html


Preliminary setup
=================

Download the docker image and load it:
------------------------------------
    wget 'http://cloudera-kudu-beta.s3.amazonaws.com/kudu-docker-1.tgz'
    docker load -i ./kudu-docker-1.tgz

Start the docker container
--------------------------
The servers inside the container default to putting their data and logs in /tmp,
so we make a directory outside of docker, and map that into the container at
/tmp.

Additionally, we run the container in "host" networking mode, so that we can
access its web UIs and Kudu without dealing with port mapping.

    mkdir vol
    docker run --name=kudu -v $(pwd)/vol:/tmp -d --net=host kudu-1

Check that it's running
-----------------------
    $ docker ps
    CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS              PORTS               NAMES
    bae3312e7e2c        kudu-1              "/usr/bin/supervisor   3 seconds ago       Up 2 seconds                            kudu                

    $ docker logs kudu
    /usr/lib/python2.7/dist-packages/supervisor/options.py:295: UserWarning: Supervisord is running as root and it is searching for its configuration file in default locations (including its current working directory); you probably want to specify a "-c" argument specifying an absolute path to a configuration file for improved security.
      'Supervisord is running as root and it is searching '
    2015-07-15 19:32:31,956 CRIT Supervisor running as root (no user in config file)
    2015-07-15 19:32:31,956 WARN Included extra file "/etc/supervisor/conf.d/supervisord.conf" during parsing
    2015-07-15 19:32:31,974 INFO RPC interface 'supervisor' initialized
    2015-07-15 19:32:31,974 CRIT Server 'unix_http_server' running without any HTTP authentication checking
    2015-07-15 19:32:31,975 INFO supervisord started with pid 1
    2015-07-15 19:32:32,977 INFO spawned: 'kudu-tablet_server' with pid 7
    2015-07-15 19:32:32,978 INFO spawned: 'kudu-master' with pid 8
    2015-07-15 19:32:33,979 INFO success: kudu-tablet_server entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
    2015-07-15 19:32:33,979 INFO success: kudu-master entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)

Visit the web UI in your browser: http://yourhost:8051/


Try a Java example:
=======================
The java example runs outside of the docker container to avoid having to
ship Java, etc. We assume you have a working Java and Maven installation.
You could install Java inside the container if you like.


Install the Java client maven repository
-----------------------------------------
Here we download a pre-made maven repository which contains a recent
build of the Kudu client for Java, and set up maven settings to point
to this local repository. (When Kudu is publically available, these
artifacts will be published to a public-facing HTTP repository).

    $ git clone git@github.com:cloudera/kudu-examples.git
    $ wget http://cloudera-kudu-beta.s3.amazonaws.com/m2-repo-2015-07-15-1.tgz
    $ tar xzf m2-repo-2015-07-15-1.tgz
    $ mkdir -p ~/.m2
    $ cat <<EOF > ~/.m2/settings.xml
    <settings>
      <profiles>
        <profile>
          <id>kudu-extra-repos</id>
          <activation>
            <activeByDefault>true</activeByDefault>
          </activation>
          <repositories>
          <repository>
              <id>kudu</id>
              <name>Kudu client</name>
              <url>file://$HOME/m2-repo</url>
              <layout>default</layout>
              <releases><enabled>true</enabled><updatePolicy>never</updatePolicy></releases>
              <snapshots><enabled>true</enabled><updatePolicy>never</updatePolicy></snapshots>
            </repository>
          </repositories>
        </profile>
      </profiles>
    </settings>
    EOF

Note that you may need to adjust the path above if you unpack the m2-repo directory
somewhere other than your home directory.

    $ cd kudu-examples/java/collectl/
    /kudu-examples/java/collectl$ mvn package
    $ java -jar target/kudu-collectl-example-1.0-SNAPSHOT.jar 2>example.log &

Now if you visit http://yourhost:8051/tablez you should see the metrics tables.


Collect some metrics
------------------------
Now install and run 'collectl' on one or more hosts to collect some metrics
into Kudu:

    $ sudo apt-get -y install collectl
    $ collectl -s+CD --export=graphite,localhost,p=/ &


Dump some data using command line debug tools
---------------------------------------------

Enter the docker container:
    $ docker exec -ti kudu bash

List the tablets hosted on the local tablet server:

    root@todd-docker-2:/# kudu-ts-cli list_tablets
    I0715 19:58:56.767596   233 ts-cli.cc:132] Connected to localhost
    Tablet id: 48ce22f5540f46bc8df235b4ffe42edb
    State: RUNNING
    Table name: metric_ids
    Start key: <start of table>
    End key: <end of table>
    Estimated on disk size: 0B
    Schema: Schema [
            0:host[string NOT NULL],
            1:metric[string NOT NULL]
    ]
    Tablet id: b20b0fbf2465463986c995851ca81e60
    State: RUNNING
    Table name: metrics2
    Start key: <start of table>
    End key: <end of table>
    Estimated on disk size: 0B
    Schema: Schema [
            0:host[string NOT NULL],
            1:metric[string NOT NULL],
            2:timestamp[int32 NOT NULL],
            3:value[double NOT NULL]
    ]

Dump the data from one of the tablets:

    root@todd-docker-2:/# kudu-ts-cli dump_tablet b20b0fbf2465463986c995851ca81e60 | head -5
    I0715 20:00:12.097029   404 ts-cli.cc:132] Connected to localhost
    (string host=todd-docker-2.vpc.cloudera.com, string metric=cpuinfo.idle.cpu0, int32 timestamp=1436990316, double value=100)
    (string host=todd-docker-2.vpc.cloudera.com, string metric=cpuinfo.idle.cpu0, int32 timestamp=1436990317, double value=100)
    (string host=todd-docker-2.vpc.cloudera.com, string metric=cpuinfo.idle.cpu0, int32 timestamp=1436990318, double value=100)
    (string host=todd-docker-2.vpc.cloudera.com, string metric=cpuinfo.idle.cpu0, int32 timestamp=1436990319, double value=100)
    (string host=todd-docker-2.vpc.cloudera.com, string metric=cpuinfo.idle.cpu0, int32 timestamp=1436990320, double value=100)


Try scanning data with Python:
----------------------------
    $ docker exec -ti kudu bash
    # cat > dump_metrics.py <<EOF
    import kudu
    c = kudu.client.Client("localhost")
    t = c.open_table("metrics2")
    s = t.scanner()
    s.open()
    while s.has_more_rows():
        for t in s.next_batch().as_tuples():
            print "\t".join(str(x) for x in t)
    EOF

    # python dump_metrics.py | less


NOTE: the python client is currently "experimental" and has known crash bugs,
missing features, etc.


Try the C++ client
-------------------------------
The docker image ships with g++, cmake, and a sample program that exercises a lot
of the C++ client API:

    $ docker exec -ti kudu /bin/bash
    root@todd-docker-2:/# cd /home/x/cpp-example/
    root@todd-docker-2:/home/x/cpp-example# cmake .
    -- Configuring done
    -- Generating done
    -- Build files have been written to: /home/x/cpp-example
    root@todd-docker-2:/home/x/cpp-example# make
    [100%] Built target sample
