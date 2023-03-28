**Authors:**

* Tim Brogan

* Jaden Gilmond

* Cameron Provost

**Documentation** --> Below

**Presentation Slides** --> [Here](https://docs.google.com/presentation/d/1V0UHKNCqBifkRQsTDoP3lfzxTqIfOamqwNlchq9u5Rw/edit#slide=id.p)

**Demo Video** --> [Here](https://drive.google.com/file/d/1I3MI2tsFJeiutNxVF8bOWn4Y353pZagp/view?usp=sharing)

# Installing HDFS Multi-Node Cluster on Ubuntu

## What is HDFS?

HDFS, or Hadoop Distributed File System, is a distributed file system designed to store and manage large amounts of data across multiple machines. HDFS is widely used in big data processing applications.

**Features:**

* *Scalability*: HDFS is designed to scale horizontally, allowing it to handle petabytes of data across thousands of hardware nodes.

* *Block-storage*: The data stored on HDFS is divided into blocks, each of which is typically 64MB or 128MB in size. Blocks are replicated across multiple DataNodes to ensure fault tolerance.

* *Fault-tolerance*: HDFS is designed to be fault-tolerant, meaning that it can continue to function even if one or more nodes fail. This is achieved through data replication across multiple nodes, with each node storing multiple copies of the data. By default, HDFS replicates each block three times, but this can be configured to a different number depending on the specific requirements of the application.

* *High throughput*: HDFS is optimized for high throughput data access, making it suitable for big data processing applications that require large-scale data processing.

**Architecture:**

* **NameNode**: The NameNode is the central component of HDFS and is responsible for managing the file system namespace and regulating access to files. It maintains a metadata table that contains information about the location and status of each block of data stored on the system.

* **DataNode**: The DataNode is responsible for storing and retrieving data from the HDFS. Each DataNode manages the data stored on its local disk and communicates with the NameNode to report the status of the blocks it stores.

![image](https://user-images.githubusercontent.com/89802481/226202449-ed9bc9bb-c25b-44ab-9e25-8dba75ffb2e3.png)

HDFS provides a simple client interface that allows users to interact with the file system. The interface provides basic file system operations such as create, read, write, and delete, as well as more advanced operations such as append and truncate.

## Installation Prerequisites

**NOTE: I'm not using vCenter machines for this guide. I'm using two Ubuntu 22.04.4 VMs in VMWare.**

Download the [Ubuntu Linux 22.04.2 ISO](https://ubuntu.com/download/desktop/thank-you?version=22.04.2&architecture=amd64)

## Install HDFS NameNode on Ubuntu 22.04.2:

### Install Java Development Kit (JDK) version 8 or higher
```
sudo apt update
sudo apt install openjdk-8-jdk
java -version
```

![image](https://user-images.githubusercontent.com/89802481/224170512-5b14d026-4048-41e8-86cf-48f1343bdce4.png)

### Install SSH Client and Server

```
sudo apt install openssh-client openssh-server
ssh -V
systemctl status sshd
```

Hadoop requires passwordless SSH between nodes for cluster operation. To enable passwordless SSH between nodes, we need to generate SSH keys and copy them to each node in the cluster.

```
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
ssh-copy-id localhost
```

Then test with:
```
ssh localhost
```

### Download [Hadoop 3.3.4](https://hadoop.apache.org/release/3.3.4.html)

```
tar -xzf hadoop-3.3.4.tar.gz
```

Note: This downloaded into my Downloads folder and I extracted it there as well.

```
nano ~/.bashrc
```

Write the following (double check your extracted hadoop-3.3.4 path!!!) at the end of the file, then save/exit:

```
export HADOOP_HOME=/home/hadoop/Downloads/hadoop-3.3.4
export PATH=$PATH:$HADOOP_HOME/bin:$HADOOP_HOME/sbin
```

Reload the .bashrc file;

``source ~/.bashrc``

Navigate to Hadoop config directory: ``hadoop-3.3.4/etc/hadoop/``

Find the commented-out ``# export JAVA_HOME=`` line in the hadoop-env.sh file and uncomment it, then add everything after the '=' sign:

``export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64``

Source: 
https://medium.com/@rohancbandara/install-openjdk-and-set-java-home-path-in-ubuntu-2ce2bc3a8fb2

The following file edit is for the DataNodes to determine where NameNode is hosted; port 9000 is where DataNodes send keep-alives:

``nano $HADOOP_HOME/etc/hadoop/core-site.xml``

```
<property>
  <name>fs.default.name</name>
  <value>hdfs://[NAMENODE_IP]:9000</value>
</property>
```

![image](https://user-images.githubusercontent.com/89802481/224373589-6e4773d4-2497-40eb-b8e6-6e9df836a040.png)

Determine how many divisions to make of a file into blocks (in this case, files will be whole with '1') in hdfs-site.xml:

```
<property>
  <name>dfs.replication</name>
  <value>1</value>
</property>
<property>
  <name>dfs.datanode.address</name>
  <value>[DATANODE_IP]:9866</value>
</property>
```

![image](https://user-images.githubusercontent.com/89802481/224374494-abc4583a-4825-4deb-9cb0-3201ad8312db.png)

I ran into errors running the following command:

``hdfs namenode -format``

This initializes the NameNode and creates the necessary directory structure for HDFS.

Fixed by changing the hadoop extracted package directory's permissions:

```
cd /home/hadoop/Downloads/hadoop-3.3.4
sudo chown -R $USER:$USER .
```

THEN run ``hdfs namenode -format`` (if it wasn't working for you either)

``start-all.sh`` to start

![image](https://user-images.githubusercontent.com/89802481/224375224-c36f5320-d812-44e0-8a8f-45c6633375fb.png)


Verify Hadoop is running by entering the following into browser:

``http://localhost:9870/``

![image](https://user-images.githubusercontent.com/89802481/224182714-a3b8741d-1667-4d33-a1ec-6da3b9acbe68.png)

![image](https://user-images.githubusercontent.com/89802481/224378820-3c24f06c-d7bc-4f21-9a3f-b478c3bd388c.png)


---------------------------------------------------------------------------

## On HDFS DataNode on Ubuntu 22.04.2:

### Install Java Development Kit (JDK) version 8 or higher

```
sudo apt update
sudo apt install openjdk-8-jdk
java -version
```

![image](https://user-images.githubusercontent.com/89802481/224170512-5b14d026-4048-41e8-86cf-48f1343bdce4.png)

### Install SSH Client and Server

```
sudo apt install openssh-client openssh-server
ssh -V
systemctl status sshd
```

Hadoop requires passwordless SSH between nodes for cluster operation. To enable passwordless SSH between nodes, we need to generate SSH keys and copy them to each node in the cluster.

```
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
ssh-copy-id localhost
```

Then test with:
```
ssh localhost
```

**I then copied the same public key to the NameNode and the previously-created NameNode's public key to the DataNode so they can communicate w/o passwords:**

On DataNode:

```
ssh-copy-id -i ~/.ssh/id_rsa.pub [namenode_username]@[namenode_IP]
```

On NameNode:

```
ssh-copy-id -i ~/.ssh/id_rsa.pub [datanode_username]@[datanode_IP]
```

Then test it by SSHing into each machine from the other.

### Download [Hadoop 3.3.4](https://hadoop.apache.org/release/3.3.4.html)

```
tar -xzf hadoop-3.3.4.tar.gz
```

Note: This downloaded into my Downloads folder and I extracted it there as well.

```
nano ~/.bashrc
```

Write the following (check your extracted hadoop-3.3.4 path!!!) at the end of the file, then save/exit:

```
export HADOOP_HOME=/home/hadoop/Downloads/hadoop-3.3.4
export PATH=$PATH:$HADOOP_HOME/bin:$HADOOP_HOME/sbin
```

Reload the .bashrc file;

``source ~/.bashrc``

Navigate to Hadoop config directory: ``hadoop-3.3.4/etc/hadoop/``

Append the following line to the commented-out ``# export JAVA_HOME=`` line in the hadoop-env.sh file:

``export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64``

Source:
https://medium.com/@rohancbandara/install-openjdk-and-set-java-home-path-in-ubuntu-2ce2bc3a8fb2

In the core-site.xml file, add the following configuration:

```
<configuration>
  <property>
    <name>fs.defaultFS</name>
    <value>hdfs://<NAMENODE_HOSTNAME>:9000</value>
  </property>
</configuration>
```

![image](https://user-images.githubusercontent.com/89802481/224376453-e78db8d4-83ef-4cb4-bc1e-26fac49bd7a3.png)


In the hdfs-site.xml file, add the following configuration:

```
<configuration>
  <property>
    <name>dfs.datanode.data.dir</name>
    <value>/path/to/data/dir</value>
  </property>
</configuration>
```

Replace /path/to/data/dir with the path to the directory on the DataNode machine where Hadoop should store the data. In my case, I created a directory called /home/[usrname]/hadoop-data

![image](https://user-images.githubusercontent.com/89802481/224185813-c397fe1f-2eb8-4b00-af34-2104d9f0a8d7.png)

Start the DataNode by running the following command:

``
hdfs datanode
``

This will start the DataNode and it should connect to the Namenode automatically.

Then check the status of the datanode by navigating to ``/home/[your_user]/Downloads/hadoop-3.3.4/bin`` with ``hdfs dfsadmin -report``

I am having errors with the ``hdfs datanode`` command and will update when I fix it. The DataNode cannot communicate with the NameNode, and I am trying to fix it.

![image](https://user-images.githubusercontent.com/89802481/224209739-8c989796-16a4-43b9-a1be-828328aeb4fb.png)

Fix:

Stop and start both the NameNode and DataNode daemons. 

On the NameNode, navigate to the ``/home/[your_user]/Downloads/hadoop-3.3.4/sbin`` directory and run:

```
stop-all.sh
start-dfs.sh
```

![image](https://user-images.githubusercontent.com/89802481/224213905-aed6a910-db0a-49e0-af1d-5cf817e80f49.png)

Navigate to the same directory on the DataNode and run;

```
stop-all.sh
hadoop-daemon.sh start datanode
```

To check if it's running, run either of the two commands:

```
jps
hdfs dfsadmin -report
```

![image](https://user-images.githubusercontent.com/89802481/224214103-be825b3e-f266-4a55-9ccd-2e375672ece4.png)

## Storing Data on DataNode

### Making Directories & Adding Files

Create a directory on the HDFS cluster:

``hdfs dfs -mkdir`` 

Put a file on the HDFS cluster:

``hdfs dfs -put``

The ``hdfs dfs -put`` command copies the specified file from the local file system to the HDFS file system. By default, the file is split into multiple blocks and distributed across the DataNodes in the Hadoop cluster.

To put a file on the HDFS cluster, you would use a command like this:

``hdfs dfs -put /path/to/local/file /path/on/hdfs``

Here, ``/path/to/local/file`` is the path to the file on the local file system, and ``/path/on/hdfs`` is the path to the directory on the HDFS file system where you want to put the file.

For example, if you created a directory ``/test`` on the HDFS file system using the ``hdfs dfs -mkdir`` command, you could put a file ``example.txt`` from your local file system into the ``/test`` directory on the HDFS file system using the following command:

``hdfs dfs -put /home/user/example.txt /test/``

This command would copy the ``example.txt`` file from your local file system to the ``/test`` directory on the HDFS file system.

### View Directory and File Contents

List the contents of a directory on the HDFS file system:

``hdfs dfs -ls`` 

For example, to list the contents of the ``/test`` directory that was created earlier, you can use the following command:

``hdfs dfs -ls /test``

List the contents of a file on the HDFS file system: 

``hdfs dfs -cat``

For example, to view the contents of the ``example.txt`` file that Was uploaded to the ``/test`` directory, you can use the following command:

``hdfs dfs -cat /test/example.txt``

---------------------------------------------------------------------------

## Apache Hive 

Apache Hive is a data warehouse infrastructure that provides data summarization, querying, and analysis using SQL-like queries. It is built on top of Apache Hadoop and HDFS (Hadoop Distributed File System), and it is designed to enable data processing of large data sets in a distributed environment.

Install Apache Hive with:

```
wget https://dlcdn.apache.org/hive/hive-4.0.0-alpha-1/hive-4.0.0-alpha-1-bin.tar.gz
tar zxvf apache-hive-4.0.0-alpha-1-bin.tar.gz
sudo mv apache-hive-4.0.0-alpha-1-bin /usr/local/hive
```

Add environment variables to the ``~/.bashrc`` file

```
nano ~/.bashrc
```

Write the following at the end of the file, then save/exit:

```
export HIVE_HOME=/usr/local/hive
export PATH=$PATH:$HIVE_HOME/bin
```

Reload the .bashrc file;

``source ~/.bashrc``

Create a new directory for Apache Hive as specified in the above environment variables.

``sudo mkdir -p /usr/local/hive/metastore_db``

And give it permissions:

``sudo chmod -R 777 /usr/local/hive/metastore_db``


You'll then need to configure the metastore database so you'll need to edit the ``hive-site.xml`` file

``sudo vi /usr/local/hive/conf/hive-site.xml`` (file location)

Add the following:

```
<property>
  <name>hive.exec.scratchdir</name>
  <value>/tmp/hive-${user.name}</value>
  <description>Scratch space for Hive jobs</description>
</property>
<property>
  <name>hive.metastore.warehouse.dir</name>
  <value>/user/hive/warehouse</value>
  <description>Location of Hive table data in HDFS</description>
</property>
<property>
  <name>javax.jdo.option.ConnectionURL</name>
  <value>jdbc:mysql://ubuntu:3306/hive?createDatabaseIfNotExist=true</value>
  <description>JDBC connect string for a JDBC metastore</description>
</property>
<property>
  <name>javax.jdo.option.ConnectionDriverName</name>
  <value>com.mysql.jdbc.Driver</value>
  <description>Driver class name for a JDBC metastore</description>
</property>
<property>
  <name>javax.jdo.option.ConnectionUserName</name>
  <value>hive</value>
  <description>Username to use against metastore database</description>
</property>
<property>
  <name>javax.jdo.option.ConnectionPassword</name>
  <value>password</value>
  <description>Password to use against metastore database</description>
</property>
<property>
  <name>hive.metastore.uris</name>
  <value>thrift://ubuntu:9083</value>
  <description>Thrift URI for the remote metastore</description>
</property>
```

Make sure to replace the values in the properties with the appropriate values for your setup. For example, replace "ubuntu" with the hostname or IP address of your Ubuntu machine, and "password" with the actual password for the hive user.

Start the hive metastore service:

``nohup /usr/local/hive/bin/hive --service metastore &``

And the the hive shell:

``/usr/local/hive/bin/hive``

Copy the Hadoop configuration files from the Ubuntu machine to the CentOS 7 machine where Hive is installed. You can do this using the scp command

``scp -r hadoopuser@ubuntu:/usr/local/hadoop/etc/hadoop /usr/local/hive/``





