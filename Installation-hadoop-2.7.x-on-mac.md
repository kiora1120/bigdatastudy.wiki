# 1. Install Homebrew 
package manager for macOs

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

http://brew.sh

# 2. Install Hadoop Using by Homebrew
maybe you can installed hadoop on your mac following as below link but you should changed hadoop version that brew taken installation hadoop version 

http://withsmilo.github.io/bigdata/2016/06/01/setup-hadoop-2.7.2-on-osx/


# 3. Basic Web Interfaces
* Resource Manager: http://localhost:50070
* JobTracker: http://localhost:8088
* Specific Node Information: http://localhost:8042

# 4. Simple Test
## hdfs command test
### ls
`hdfs dfs -ls /`

### put a file
`# hdfs dfs -put targetFile destination`

`hdfs dfs -put README.txt /`

### get a file
`# hdfs dos -get targetFilePath destination`

`hdfs dfs -get /README.txt .`

