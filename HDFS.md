# Installing Hadoop 3.3.4 Multi-Node Cluster on UBUNTU LINUX****

### Install Hadoop NameNode on controller-timothy:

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
  <value>hdfs://localhost:9000</value>
</property>
```

![image](https://user-images.githubusercontent.com/89802481/224203578-8e56dd7d-9f76-4bb9-965a-32a084539526.png)

Determine how many divisions to make of a file into blocks (in this case, files will be whole with '1') in hdfs-site.xml:

```
<property>
  <name>dfs.replication</name>
  <value>1</value>
</property>
```

![image](https://user-images.githubusercontent.com/89802481/224203780-c15243d1-b5cc-4230-be4d-89e04553f4ad.png)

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

Verify Hadoop is running by entering the following into browser:

``http://localhost:9870/``

![image](https://user-images.githubusercontent.com/89802481/224182714-a3b8741d-1667-4d33-a1ec-6da3b9acbe68.png)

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

I am having errors with this command and will update when I fix it. The DataNode cannot communicate with the NameNode, and I am trying to fix it.







