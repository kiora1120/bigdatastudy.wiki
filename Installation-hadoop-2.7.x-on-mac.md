# 1. Install Homebrew 
package manager for macOs

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

http://brew.sh

# 2. Install Hadoop Using by Homebrew
maybe you can installed hadoop on your mac following as below link but you should changed hadoop version that brew taken installation hadoop version 

http://withsmilo.github.io/bigdata/2016/06/01/setup-hadoop-2.7.2-on-osx/


# 3. Basic Web Interfaces
* Resource Manager: [http://localhost:50070](http://localhost:50070)
* JobTracker: [http://localhost:8088](http://localhost:8088)
* Specific Node Information: [http://localhost:8042](http://localhost:8042)

# 4. Simple Test
## 4.1 hdfs command test
### ls
`hdfs dfs -ls /`

### put a file
`# hdfs dfs -put targetFile destination`

`hdfs dfs -put README.txt /`

### get a file
`# hdfs dos -get targetFilePath destination`

`hdfs dfs -get /README.txt .`

### cat
`hdfs dfs -cat /README.txt`

## 4.2 WordCount MR Test
### Download MR sample jar
https://www.dropbox.com/s/cyuah7lc31g0x3h/hadoop-mapreduce-examples-2.6.0.jar?dl=1
### Put a text file into HDFS
`hdfs dfs -put README.txt /`

### Execute Jar
`hadoop jar ~/Downloads/hadoop-mapreduce-examples-2.6.0.jar wordcount -files README.txt /input /output`

## Cat out file of word counting result
`hdfs dfs -cat /output/part-r-00000`

# 0. References
* https://hadoop.apache.org/docs/stable/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html#Example:_WordCount_v1.0
* https://amodernstory.com/2014/09/23/installing-hadoop-on-mac-osx-yosemite/
* http://withsmilo.github.io/bigdata/2016/06/01/setup-hadoop-2.7.2-on-osx/