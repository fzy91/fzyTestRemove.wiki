如何查看TRM日志
http://3ms.huawei.com/km/groups/1503825/blogs/details/5590177

设置环境变量：
export PAAS_CRYPTO_PATH=/var/paas/srv/kubernetes;
alias kubectl='/var/paas/kubernetes/kubectl --client-certificate=${PAAS_CRYPTO_PATH}/server.cer --client-key=${PAAS_CRYPTO_PATH}/server_key.pem --certificate-authority=${PAAS_CRYPTO_PATH}/ca.crt -s https://kubernetes.default.svc.cluster.local:443';

获取TRM的POD状态及所在IP
 kubectl get pod -n manage | grep trm
 kubectl get pod -n manage -o wide | grep trm
 kubectl describe node  -n manage | grep Addr
 100.109.222.238    100.109.185.10
 
 进容器
 kubectl exec -ti    -n manage sh

删除pod
kubectl delete pod -n manage     --grace-period=0 --force
加--grace-period=0 --force为强制删除或者--cascade=false
 

 
获取TRM服务地址IP：
 kubectl get service -n manage | grep trm
 
 
  sudo docker images |grep tenant-resource-manager 
  sudo docker rmi   -f 
 
 载入现成镜像（CI出的镜像）及更换
 sudo docker load -i tenant-resource-manager-2.5.29.tar.gz
 sudo docker images |grep tenant-resource-manager 
 sudo docker tag da1c880715a7 100.109.222.96:20202/root/tenant-resource-manager:2.6.4
 sudo docker push 100.109.222.96:20202/root/tenant-resource-manager:2.6.4
 kubectl  edit deploy -n manage trm-apiserver
 
 
 
 更新镜像（自己编译的tar包）
 sudo docker run  -idt 100.109.222.96:20202/root/tenant-resource-manager:2.4.17 sh
 
 sudo docker cp /home/paas/teenant-resource-manager.tgz id:/home/paas
 
 sudo docker exec -it id sh
 cd /var/paas/tenant-resource-manager
 rm –rf  *
 cp /home/paas/[文件压缩包]  ./
 tar -zxvf tenant-resource-manager.tgz
 chown –R paas:paas *
 chmod +x start.sh
 exit
 
 sudo docker commit id 100.109.222.96:20202/root/tenant-resource-manager:2.4.19
 sudo docker push 100.109.222.96:20202/root/tenant-resource-manager:2.4.18
 
 kubectl  edit deploy -n manage trm-apiserver
 
 
 
 连接数据库
 kubectl get pod -n manage -o wide | grep dbagent
 ssh IP（dbagent所在IP）
 cd /opt/paas/oss/manager/apps/DBAgent/bin/
 ./dbsvc_adm -cmd query-db-instance | grep mysql | grep paasdbsvr

sudo  /opt/mysql/bin/mysql -h 172.31.30.206 -udbuser -P32080 -pAdmin@123 

sudo /opt/mysql/bin/mysql -h dbproxyservice.manage.svc.cluster.local --port=26556 -u ossdbuser -pChangeme_123

PAAS管理员账号
op_svc_servicestage  QAZ2wsx@123!

更改数据库端口
 kubectl get secret -n manage | grep trm
 kubectl get secret appdb-trm -n manage -o yaml
 echo MjY1NTY= | base64 -d
 echo 27000 | base64
 kubectl edit secret appdb-trm -n manage
 
到一个trm pod的节点上，
docker ps -a |grep tenant-resource-manager 查看容器的ip，
docker pause contianer id，这个容器就暂停了，
docker unpause contianer id 继续容器

 kubectl get endpoints -n manage |grep trm 查看情况
 
 
kubectl get  --all-namespaces|grep trm-test001
kubectl delete secret aeskey -n trm-test001
kubectl delete secret default-token-7cmqd -n trm-test001


项目AESKEY查：
export ETCDCTL_API=3
ETCDCTL_API=3 /start-etcd --cacert /var/paas/kubernetes/cert/ca.crt --cert /var/paas/kubernetes/cert/tls.crt --key /var/paas/kubernetes/cert/tls.key --endpoints https://etcd-0.etcd.manage.svc.cluster.local:4001,https://etcd-1.etcd.manage.svc.cluster.local:4001,https://etcd-2.etcd.manage.svc.cluster.local:4001 get /registry/secrets/cse  --prefix --keys-only 

项目AESKEY删：
export ETCDCTL_API=3
ETCDCTL_API=3 /start-etcd --cacert /var/paas/kubernetes/cert/ca.crt --cert /var/paas/kubernetes/cert/tls.crt --key /var/paas/kubernetes/cert/tls.key --endpoints https://etcd-0.etcd.manage.svc.cluster.local:4001,https://etcd-1.etcd.manage.svc.cluster.local:4001,https://etcd-2.etcd.manage.svc.cluster.local:4001 del /registry/secrets/cse-system/aeskey
 
 
 
 manage面
export PAAS_CRYPTO_PATH=/var/paas/srv/kubernetes/; export API_SERVERS=$(ps -ef -ww | grep "/kubelet" | egrep -o 'api-servers=https://([0-9]*.){3}[0-9]*:[0-9]*' | awk -F"=" '{print $2}'); echo $API_SERVERS; alias o='/var/paas/kubernetes/kubectl --client-certificate=$PAAS_CRYPTO_PATH/server.cer --client-key=$PAAS_CRYPTO_PATH/server_key.pem --certificate-authority=$PAAS_CRYPTO_PATH/ca.cer -s $API_SERVERS'; mkdir -p /tmp/cfe/key; export keydir=/tmp/cfe/key; o get secret -n manage tenant-management-cfe-controller -o yaml > $keydir/cfe-controller.yaml; echo $(cat $keydir/cfe-controller.yaml | grep ca.crt | awk '{print $2}') | base64 -d > $keydir/ca.crt; echo $(cat $keydir/cfe-controller.yaml | grep tls.crt | awk '{print $2}') | base64 -d > $keydir/tls.crt; echo $(cat $keydir/cfe-controller.yaml | grep "tls.key:" |awk '{print $2}') | base64 -d > $keydir/tls.key; alias m='/var/paas/kubernetes/kubectl --client-certificate=$keydir/tls.crt --client-key=$keydir/tls.key --certificate-authority=$keydir/ca.crt -s https://kube-apiserver.manage.svc.cluster.local:5443'; 
 
 export PAAS_CRYPTO_PATH=/var/paas/srv/kubernetes/; \
alias x='/var/paas/kubernetes/kubectl --client-certificate=$PAAS_CRYPTO_PATH/server.cer --client-key=$PAAS_CRYPTO_PATH/server_key.pem --certificate-authority=$PAAS_CRYPTO_PATH/ca.cer -s $API_SERVERS'; \
export API_SERVERS=$(ps -ef -ww | grep "/kubelet" | egrep -o 'api-servers=https://([0-9]*.){3}[0-9]*:[0-9]*' | awk -F"=" '{print $2}'); echo $API_SERVERS;export keydir=/tmp/cfe/key; \
mkdir -p /tmp/cfe/key;x get secret -n manage tenant-management-cfe-controller -o yaml > $keydir/cfe-controller.yaml; \
echo $(cat $keydir/cfe-controller.yaml | grep ca.crt | awk '{print $2}') | base64 -d > $keydir/ca.crt; \
echo $(cat $keydir/cfe-controller.yaml | grep tls.crt | awk '{print $2}') | base64 -d > $keydir/tls.crt; \
echo $(cat $keydir/cfe-controller.yaml | grep "tls.key:" |awk '{print $2}') | base64 -d > $keydir/tls.key; \
alias k='/var/paas/kubernetes/kubectl --client-certificate=$keydir/tls.crt --client-key=$keydir/tls.key --certificate-authority=$keydir/ca.crt -s https://kube-apiserver.manage.svc.cluster.local:5443';
 
export PAAS_CRYPTO_PATH=/var/paas/srv/kubernetes;export KUBERNETES_MASTER=$(ps -ef |grep kubelet |grep :6443 |sed -e 's/^.*\(servers=[^ ]*\).*$/\1/' | cut -d "=" -f 2);alias kubectl="/var/paas/kubernetes/kubectl --client-certificate=/var/paas/srv/kubernetes/server.cer --client-key=/var/paas/srv/kubernetes/server_key.pem --certificate-authority=/var/paas/srv/kubernetes/ca.crt";TMOUT=0;mkdir -p /tmp/key/;kubectl get secret --namespace=manage tenant-management-cfe-controller -o yaml > /tmp/key/cfe-controller.yaml;echo $(cat /tmp/key/cfe-controller.yaml | grep ca.crt | awk '{print $2}') | base64 -d > /tmp/key/ca.crt;echo $(cat /tmp/key/cfe-controller.yaml | grep tls.crt | awk '{print $2}') | base64 -d > /tmp/key/tls.crt;echo $(cat /tmp/key/cfe-controller.yaml | grep "tls.key:" | awk '{print $2}') | base64 -d > /tmp/key/tls.key ;export PAAS_CRYPTO_PATH=/var/paas/srv/kubernetes;alias x="kubectl --client-certificate=/tmp/key/tls.crt --client-key=/tmp/key/tls.key --certificate-authority=/tmp/key/ca.crt -s https://kube-apiserver.manage.svc.cluster.local:5443";x get namespace


echo 27000 | base64

 kubectl get secret -n manage | grep trm
 kubectl get secret appdb-trm -n manage -o yaml
 echo MjY1NTY= | base64 -d
 echo 27000 | base64
 kubectl edit secret appdb-trm -n manage
kubectl get secret appdb-trm -n manage -o yaml

 sudo su
 kubectl edit secret appdb-trm -n manage
 echo 27000 | base64
 echo 27000 | base64
 kubectl edit secret appdb-trm -n manage
 kubectl get pod -n manage | grep trm
 kubectl delete pod  -n manage
 kubectl get pod -n manage | grep trm
 

  kubectl get svc -n manage trm-apiserver
 
export PAAS_CRYPTO_PATH=/var/paas/srv/kubernetes;
alias kubectl='/var/paas/kubernetes/kubectl --client-certificate=${PAAS_CRYPTO_PATH}/server.cer --client-key=${PAAS_CRYPTO_PATH}/server_key.pem --certificate-authority=${PAAS_CRYPTO_PATH}/ca.crt -s https://kubernetes.default.svc.cluster.local:443';

 kubectl get secret -n manage | grep trm
 kubectl get secret appdb-trm -n manage -o yaml
 echo MjY1NTQ= | base64 -d
 
 
 镜像更换
 sudo docker load -i tenant-resource-manager-2.5.29.tar.gz
 sudo docker images |grep tenant-resource-manager 
 sudo docker tag da1c880715a7 100.109.222.96:20202/root/tenant-resource-manager:2.6.4
 sudo docker push 100.109.222.96:20202/root/tenant-resource-manager:2.6.4
 kubectl  edit deploy -n manage trm-apiserver
 
 sudo docker rmi -f 
 

连接数据库：

数据库常用命令：
show databases;

create database projectmanager;

use database projectmanager;
show tables;
select * from table_name;

INSERT  INTO `project`  VALUES('f3a4469239164d798d62a33321dd0333','fzytest001','{}','fzytest001',1,'260e3bacf64046838a88dd9ce9588c50','260e3bacf64046838a88dd9ce9588c50',0)

delete from table_name where domain_id='';


TRM卸载后重装失败
sudo su root
cd /etc/docker/certs.d/100.109.34.121:20202 
curl -k -X GET -H "Content-Type: Application/json" https://10.120.194.96:32800/v2/charts --cacert ./ca.crt --cert ./client.cert --key ./client.key

curl -k -X GET -H "Content-Type: Application/json" https://10.254.174.93:32800/v2/charts --cacert ./ca.crt --cert ./client.cert --key ./client.key



容器化DBM问题请找（朱浩352811，王赞wwx471913，卫德华)
IAM接口人wangabin WX438401


172route
route add 172.0.0.0 mask 255.0.0.0 172.0.0.10

128route
172route
route add 172.0.0.0 mask 255.0.0.0 172.0.0.10

128route
route add 128.118.0.0/16 128.8.0.1

op_svc_pom   manage
op_svc_cfe   kube-system
op_svc_cse   cse-system

