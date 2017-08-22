# Prerequisites
* Java 1.8
* Python 3.6 with Anaconda as default Python interpreter (overwrite PATH environment variable)

<p align="center">
  <img src="https://zeppelin.apache.org/assets/themes/zeppelin/img/zeppelin_classic_logo.png" width=200 alt="alpenglow"/>
</p>

# Installing Zeppelin and adding the tutorial notebooks
* Download Zeppelin 0.7.2 from [download_page](http://www.apache.org/dyn/closer.cgi/zeppelin/zeppelin-0.7.2/zeppelin-0.7.2-bin-all.tgz)
* Extract 
* Start Zeppelin with 

`bin/zeppelin-daemon.sh start`
* Add git remote in the _notebook_ folder 

`git remote add origin https://github.com/rpalovics/recsys-2017-online-learning-tutorial.git`

* Pull the repository with 

`git pull origin master`

### Success verification
* Open [http://localhost:8080](http://localhost:8080)
* Reload notebooks  

<p align="center">
  <img src="https://github.com/rpalovics/Alpenglow/blob/master/misc/alpenglow.png?raw=true" width=200 alt="alpenglow"/>
</p>

# Alpenglow installation

<p align="center">
  <img src="http://hsto.org/files/b50/94b/39c/b5094b39c19a4d4d8ad532225e67a91f.png
?raw=true" width=200 alt="alpenglow"/>
</p>

# Flink Parameter Server implementation

* Download ParameterServer JAR from [here](http://info.ilab.sztaki.hu/~bdaniel/)
* In the upper left corner click on your user name (anonymous), then Interpreter. Search for _flink_ and _edit_ the Flink interpreter.
* In the dependencies, add a path to the jar. E.g.:

/home/bdaniel/IdeaProjects/flink-ps/target/scala-2.11/flink-ps_2.11-0.1.0.jar
* Set the property _taskmanager.numberOfTaskSlots_ to 4 (this allows higher parallelism)
* Hit the _'+'_ at the end of the new lines and then _save_ in the bottom left corner


# Spark on Windows
* Download _winutils.exe_ from [here](https://github.com/steveloughran/winutils/blob/master/hadoop-2.7.1/bin/winutils.exe)
* Create folder C:/hadoop/bin and copy _winutils.exe_ here
* Create HADOOP_HOME system environment variable and set it to C:/hadoop
* In Zeppelin in the upper left corner click on your user name (anonymous), then Interpreter. Search for _spark_ and _edit_ the Spark interpreter
* Set the property _zeppelin.spark.useHiveContext_ to false
