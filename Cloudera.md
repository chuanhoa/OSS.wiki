Cloudera

http://archive.cloudera.com/cdh5/cdh/5/hadoop/

curl -u admin:admin "http://lion:7180/api/v1/clusters"
curl -X POST -u admin:admin "http://lion:7180/api/v1/clusters/Cluster%201/commands/restart"
curl -u admin:admin "http://lion:7180/api/v1/clusters/<Cluster name>/commands/restart"

lsblk
hdparm -t /dev/sda

https://blogs.msdn.microsoft.com/timomta/2015/06/11/how-to-convert-a-vmware-vmdk-to-hyper-v-vhd/

### URL
<CM>:7180
<HistoryServer>:19888




yum repolist
yum list mysql

ps aux | grep java
free -m


http://<CM>:7180
training@lion:~$ java -version ; echo $JAVA_HOME ; env | grep PATH
java version "1.7.0_67"
Java(TM) SE Runtime Environment (build 1.7.0_67-b01)
Java HotSpot(TM) 64-Bit Server VM (build 24.65-b04, mixed mode)
/usr/java/default
PATH=/usr/lib64/qt-3.3/bin:/usr/local/bin:/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/sbin:/sbin:/usr/java/jdk1.7.0_67-cloudera/bin:/usr/java/default/bin:/home/training/bin:/home/training/training_materials/admin/scripts
training@lion:~$ sudo rpm -qa | grep python-2.6
python-2.6.6-52.el6.x86_64
training@lion:~$ chkconfig | grep mysqld
mysqld         	0:off	1:off	2:on	3:on	4:on	5:on	6:off
training@lion:~$ sudo service mysqld status
mysqld (pid  1369) is running...
training@lion:~$ java -version ; echo $JAVA_HOME ; env | grep PATH
java version "1.7.0_67"
Java(TM) SE Runtime Environment (build 1.7.0_67-b01)
Java HotSpot(TM) 64-Bit Server VM (build 24.65-b04, mixed mode)
/usr/java/default
PATH=/usr/lib64/qt-3.3/bin:/usr/local/bin:/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/sbin:/sbin:/usr/java/jdk1.7.0_67-cloudera/bin:/usr/java/default/bin:/home/training/bin:/home/training/training_materials/admin/scripts
training@lion:~$ sudo rpm -qa | grep python-2.6
python-2.6.6-52.el6.x86_64
training@lion:~$ chkconfig | grep mysqld
mysqld         	0:off	1:off	2:on	3:on	4:on	5:on	6:off
training@lion:~$ sudo service mysqld status
mysqld (pid  1369) is running...

training@lion:/etc$ cat /etc/redhat-release /etc/system-release
CentOS release 6.4 (Final)
CentOS release 6.4 (Final)
training@lion:/etc$ 

ssh training@lion ip addr

Firefox - Use System Proxy
[training@localhost Desktop]$ cat ~/bin/start_SOCKS5_proxy.sh
#!/bin/bash

PID="`/usr/bin/pgrep -f '\<[s]sh .*-D 80'`"
if [ -n "$PID" ]
then
  echo 'Aborting - one or more SOCKS5 proxies are already running.'
  echo 'Process ID(s):' $PID'.'
  exit 1
else
  echo -e "\n$HOSTNAME Running ${0##*/}."
  sudo ssh -p 443 -D 80 -g training@elephant
  echo -e "\n$HOSTNAME ${0##*/} done."
fi[training@localhost Desktop]$ 

