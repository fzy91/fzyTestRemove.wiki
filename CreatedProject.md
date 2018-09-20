#获取token和domainid
curl -i -k -s -H 'Accept:application/json' -H 'Content-Type:application/json;charset=utf8' -X POST -d'{"auth": {"identity":{"methods": ["password"],"password":{"user": {"name":"'$TENANT_NAME'","password":"'$TENANT_PASSWD'","domain": {"name":"'$TENANT_NAME'"}}}},"scope": {"domain":{"name": "'$TENANT_NAME'"}}}}' "https://$IAM_IP:${IAM_PORT}/v3/auth/tokens"  > domain_info.txt
success=`cat domain_info.txt | grep "201 Created" | wc -l`
if [ $success -eq 0 ];then    
    echo "get domain token from iam failed"
    exit 1
fi

token=`cat domain_info.txt | grep "X-Subject-Token" | awk '{print $2}'`
if [ -z "$token" ];then
    echo "get domain token from iam failed"
    exit 1
fi

sed -n '/token/p' domain_info.txt > domain_body.json
domainID=`cat domain_body.json | ./jq '.token.user.domain.id' | awk -F '"' '{print $2}'`
if [ -z "$domainID" ];then
    echo "get domain id from iam failed"
    exit 1
fi

TAG_M=`date +%-m`
TAG_D=`date +%-d`
TAG_H=`date +%-H`
TAG_MIN=`date +%-M`
TAG_S=`date +%-S`
PROJECT_NAME=trm-test-project-${TAG_M}-${TAG_D}-${TAG_H}-${TAG_MIN}-${TAG_S}

curl -i -k -H "x-auth-token:$token" -X POST https://100.106.72.168:30210/trm/v2/projects -d '{"project_name":"trm-test-project-01","description":"testprojecttrm-description",
    "label":"dev","domain_id":"'$domainID'","domain_name":"trm_test","alias":"testalias","project_id":"","enable_dynamic_provisioning ":false,"from_external_iam":false}'  > project_info.txt
success=`cat project_info.txt | grep "201 Created" | wc -l`

if [ $success -eq 0 ];then    
    echo "Created project failed"
    exit 1
fi