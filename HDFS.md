# Installing Hadoop 3.3.4 Multi-Node Cluster on UBUNTU LINUX****

**NOTE: I'm not using vCenter machines for this. I'm using two Ubuntu Linux VMs in VMWare.**

https://ubuntu.com/download/desktop/thank-you?version=22.04.2&architecture=amd64

### Install Hadoop NameNode on Ubuntu machine:

#### Install Java Development Kit (JDK) version 8 or higher
```
sudo apt update
sudo apt install openjdk-8-jdk
java -version
```

![image](https://user-images.githubusercontent.com/89802481/224170512-5b14d026-4048-41e8-86cf-48f1343bdce4.png)

#### Install SSH Client and Server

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

#### Download [Hadoop 3.3.4](https://hadoop.apache.org/release/3.3.4.html)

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

### On DataNode

#### Install Java Development Kit (JDK) version 8 or higher

```
sudo apt update
sudo apt install openjdk-8-jdk
java -version
```

![image](https://user-images.githubusercontent.com/89802481/224170512-5b14d026-4048-41e8-86cf-48f1343bdce4.png)

#### Install SSH Client and Server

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

#### Download [Hadoop 3.3.4](https://hadoop.apache.org/release/3.3.4.html)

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

``
stop-all.sh
start-dfs.sh
``

![image](https://user-images.githubusercontent.com/89802481/224213905-aed6a910-db0a-49e0-af1d-5cf817e80f49.png)

Navigate to the same directory on the DataNode and run;

``
stop-all.sh
hadoop-daemon.sh start datanode
``

To check if it's running:

``jps``

or 

``hdfs dfsadmin -report``

![image](https://user-images.githubusercontent.com/89802481/224214103-be825b3e-f266-4a55-9ccd-2e375672ece4.png)

### Data Storage on DataNode

After you create a directory on the HDFS cluster using the ``hdfs dfs -mkdir`` command, you can put a file on the HDFS cluster using the ``hdfs dfs -put`` command.

The ``hdfs dfs -put`` command copies the specified file from the local file system to the HDFS file system. By default, the file is split into multiple blocks and distributed across the DataNodes in the Hadoop cluster.

To put a file on the HDFS cluster, you would use a command like this:

``hdfs dfs -put /path/to/local/file /path/on/hdfs``

Here, /path/to/local/file is the path to the file on the local file system, and /path/on/hdfs is the path to the directory on the HDFS file system where you want to put the file.

For example, if you created a directory /test on the HDFS file system using the hdfs dfs -mkdir command, you could put a file example.txt from your local file system into the /test directory on the HDFS file system using the following command:


``hdfs dfs -put /home/user/example.txt /test/``

This command would copy the example.txt file from your local file system to the /test directory on the HDFS file system.

Yes, you can see the directory on the HDFS file system from a DataNode. When you create a directory on the HDFS file system using the hdfs dfs -mkdir command, the directory is replicated across multiple DataNodes in the Hadoop cluster. So, any DataNode in the cluster can see the directory and the files within it.

You can use the ``hdfs dfs -ls`` command to list the contents of a directory on the HDFS file system. For example, to list the contents of the /test directory that you created earlier, you can use the following command:

``hdfs dfs -ls /test``

This command would show the files and directories within the /test directory on the HDFS file system.

Similarly, you can use the ``hdfs dfs -cat`` command to view the contents of a file on the HDFS file system. For example, to view the contents of the example.txt file that you uploaded to the /test directory, you can use the following command:

``hdfs dfs -cat /test/example.txt``

This command would display the contents of the example.txt file on the console.

### Apache Hive 







