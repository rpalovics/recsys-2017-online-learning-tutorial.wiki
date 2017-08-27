# Prerequisites
* Java 1.8
* Git

<p align="center">
  <img src="https://zeppelin.apache.org/assets/themes/zeppelin/img/zeppelin_classic_logo.png" height=100 alt="zeppelin"/>
</p>

# Installing Zeppelin and adding the tutorial notebooks
* Download Zeppelin 0.7.2 from [download_page](http://www.apache.org/dyn/closer.cgi/zeppelin/zeppelin-0.7.2/zeppelin-0.7.2-bin-all.tgz)
* Extract 
* Start Zeppelin with: Mac/Linux: `bin/zeppelin-daemon.sh start`, Windows: `bin\zeppelin.cmd` (with cmd)
* Add git remote in the _notebook_ folder `git remote add origin https://github.com/rpalovics/recsys-2017-online-learning-tutorial.git`

* Pull the repository with `git pull origin master`

### Success verification
* Open [http://localhost:8080](http://localhost:8080)
* Reload notebooks (refresh icon to the right of "Notebook" in the left column)

<p align="center">
  <img src="http://hsto.org/files/b50/94b/39c/b5094b39c19a4d4d8ad532225e67a91f.png" height=100 alt="flink"/>
</p>

# Add Parameter Server implementation as external JAR for Flink interpreter

* In the upper right corner click on your user name (anonymous), then Interpreter. Search for _flink_ and _edit_ the Flink interpreter.
* In the dependencies, add this path to the jar:

notebook/dep/flink-ps_2.11-0.1.0.jar
* Set the property _taskmanager.numberOfTaskSlots_ to 4 (this allows higher parallelism)
* Hit the _'+'_ at the end of the new lines and then _save_ in the bottom left corner
* Mac or Linux: after reading the next section, you are done! Go and [download the dataset](https://github.com/rpalovics/recsys-2017-online-learning-tutorial#dataset). Windows: after reading the next section, continue to reading the last one on this page: *Spark on Windows*

# Selecting interpreters
When you open a notebook for the first time, you may be greeted with the following box:

![kernels](https://raw.githubusercontent.com/rpalovics/recsys-2017-online-learning-tutorial/master/figs/kernels.png)

Zeppelin support a number of interpreters, you have to choose the appropriate *default* one for each notebook. Do this by dragging the name of the interpreter to the top and clicking *save*. The appropriate default interpreters are:
1. **Python** for the *Alpenglow* (1st) and for the *Batch comparison* (2nd) notebooks
2. **Flink** for the *Flink batch and online training* (3rd) notebook

# Spark on Windows
* Download _winutils.exe_ from [here](https://github.com/steveloughran/winutils/blob/master/hadoop-2.7.1/bin/winutils.exe)
* Create folder C:/hadoop/bin and copy _winutils.exe_ here
* Create HADOOP_HOME system environment variable and set it to C:/hadoop
* In Zeppelin in the upper left corner click on your user name (anonymous), then Interpreter. Search for _spark_ and _edit_ the Spark interpreter
* Set the property _zeppelin.spark.useHiveContext_ to false
