
* Download hive from www.apache.org
  Click on hive 1.2.1 and download the hive 1.2.1 bin tar file.
* Extract the tar file from Download folder using tar -xvzf apache-hive-1.2.1-bin.tar.gz 
* Move it to hdfs home directory 
* Use the commands   

  **mv apache-hive.1.2.1-bin  hive**   
  **sudo mv hive /usr/local/**
  **sudo chown  -R hduser:hadoop  /usr/local/hive**   
  **nano  ~/.bashrc**   
  (Write the below content before the #Hadoop variables end, and Save it and close.)    
  **export HIVE_HOME=/usr/local/hive**   
  **export PATH=$PATH:$HIVE_HOME/bin**
  
  **source ~/.bashrc**   
  **hadoop fs -mkdir  -p /tmp/hive**   
  **hadoop fs -mkdir  -p  /user/hive/warehouse**   
  **hadoop fs -chmod g+w /tmp/hive**   
  **hadoop fs -chmod g+w /user/hive/warehouse**   
  **sudo mkdir /usr/local/hive/iotmp**   
  **sudo chown  -R hduser:hadoop /usr/local/hive/iotmp**   
  **sudo chmod 777 /usr/local/hive/iotmp**   
  **hadoop fs -chmod 777 /tmp/hive**   

  **cd /usr/local/hive/conf**   
  **cp hive-default.xml.template hive-site.xml**   
  **gedit hive-site.xml or nano hive-site.xml**    
Change the properties

`<property>   `

    `<name>hive.exec.scratchdir</name>   `

    `<value>**/tmp/hive**</value>   `

    `<description>HDFS root scratch dir for Hive jobs which gets created with write all (733) permission. For each connecting user, an HDFS scratch dir: ${hive.exec.scratchdir}/&lt;username&gt; is created, with ${hive.scratch.dir.permission}.</description>   `

  `</property>  `

  `<property>`

    `<name>hive.exec.local.scratchdir</name>   `

    `<value>**/usr/local/hive/iotmp**</value>   `

    `<description>Local scratch space for Hive jobs</description>   `

  `</property>`

  `<property>   `

    `<name>hive.downloaded.resources.dir</name>   `

    `<value>**/usr/local/hive/iotmp**</value>   `

    `<description>Temporary local directory for added resources in the remote file system.</description>   `

  `</property>`

`<property>   `

   `<name>hive.querylog.location</name>   `

    `<value>**/usr/local/hive/iotmp**</value>  `

    `<description>Location of Hive run time structured log file</description>`

 `</property>   `

`<property>  `
    `<name>javax.jdo.option.ConnectionURL</name>   `

    `<value>**jdbc:derby:;databaseName=/usr/local/hive/metastore_db;create=true**</value>   `

    `<description>JDBC connect string for a JDBC metastore</description>   `

  `</property>  `

 **nano hive-env.sh**   
      **export HADOOP_USER_CLASSPATH_FIRST=true**   
  **hive**   
  (Installation complete and we get)   
  hive>