## 脚本定期清理Kafka日志文件
默认kafka是按天切割日志的，而且不删除，以下是个简单的脚本来清理这些日志，主要是清理server.log和controller.log：
````shell
[root@log1 kafka_2.11-0.9.0.1]# vim clean_kafkalog.sh
#!/bin/bash
###Description:This script is used to clear kafka logs, not message file.
###Written by: jkzhao - jkzhao@wisedu.com  
###History: 2016-04-18 First release.

# log file dir.
logDir=/usr/local/kafka_2.11-0.9.0.1/logs

# Reserved 7 files.
COUNT=7

ls -t $logDir/server.log* | tail -n +$[$COUNT+1] | xargs rm -f
ls -t $logDir/controller.log* | tail -n +$[$COUNT+1] | xargs rm -f
ls -t $logDir/state-change.log* | tail -n +$[$COUNT+1] | xargs rm -f
ls -t $logDir/log-cleaner.log* | tail -n +$[$COUNT+1] | xargs rm –f
````
## 赋予脚本执行权限：
```shell 
[root@log1 kafka_2.11-0.9.0.1]# chmod +x clean_kafkalog.sh 
```
## 每个Kafka集群节点配置周期性任务，每个星期日的0点0分执行：
```shell
[root@log1 logs]# crontab -e
0 0 * * 0 /usr/local/kafka_2.11-0.9.0.1/clean_kafkalog.sh
```