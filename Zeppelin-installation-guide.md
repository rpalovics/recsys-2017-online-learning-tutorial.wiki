# Zeppelin installation guide
## Linux
### Prerequisites
* Java 1.8
* Python 3.6 with Anaconda
### Step-by-step guide
* Download Zeppelin 0.7.2 from [download_page](http://www.apache.org/dyn/closer.cgi/zeppelin/zeppelin-0.7.2/zeppelin-0.7.2-bin-all.tgz)
* Extract where you want
* Add git remote to the bin/notebook folder 

`git remote add origin https://github.com/rpalovics/recsys-2017-online-learning-tutorial.git`

* Pull the repository with 

`git pull origin master`
### Success verification
* Run zeppelin daemon:

`bin/zeppelin-daemon.sh start`
* Open [http://localhost:8080](http://localhost:8080)
### Use an external library
* Download ParameterServer JAR from repository
* In the upper left corner click on your user name (anonymous), then Interpreter. Search for _flink_ and _edit_ the Flink interpreter.
* Add the following property (this allow higher parallelism): 

taskmanager.numberOfTaskSlots 4
* In the dependencies, add a path to the jar. E.g.:

/home/bdaniel/IdeaProjects/flink-ps/target/scala-2.11/flink-ps_2.11-0.1.0.jar
* Hit the _'+'_ at the end of the new lines and then _save_ in the bottom left corner



## Windows
### Prerequisites
### Step-by-step guide
### Success verification
