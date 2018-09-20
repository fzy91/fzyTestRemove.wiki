#!/bin/bash
root_path=$(cd "$(dirname "$0")"; pwd)
project_path=${root_path%/*}
src_path="${project_path}/src"
bin_path="${project_path}/bin"
workspace="${src_path}/trm"


if [ ! -d "$src_path" ]; then
	echo "Can't found source path: $src_path"
	exit 1
fi

#get dependencies
if [ ! -d "${workspace}/vendor" ]; then
    pushd ${workspace}
    chmod +x ../../build/gom
    ../../build/gom install
    popd
fi

export CGO_LDFLAGS=-L${project_path}/src/code.huawei.com
export LD_LIBRARY_PATH=${project_path}/src/code.huawei.com

#GOPATH
export GOPATH=${project_path}:${workspace}/vendor/:$GOROOT

cd "$src_path"
if [ ! -d logs ]; then
	mkdir logs
else
	rm -rf logs/*
fi

rm -rf tenant-resource

#go fmt
pkglist=$(find ./ -type d \
\( -path "./trm/conf" -o -path "./trm/vendor/*" -o -path "./logs" -o -path "./github.com/gopkg.in" -o -path "./github.com" -o -path "./code.huawei.com/*" -o -path "./code.huawei.com" -o -path "./auditlog/*" -o -path "./paas_lager/*" \) \
-a -prune -o -printf "%n %p\n" | grep '^2 '| cut -d " " -f 2)
notfmt=$(go fmt ${pkglist})
if [  "X$notfmt" != "X" ]; then
        echo "go fmt [FAIL]"
        echo $notfmt
        exit 1
fi
echo -e "\e[1;42m go fmt OK! \e[0m"
go tool vet ${pkglist}
vetResult=$?
if [ $vetResult -ne 0 ]; then
	echo "go vet [FAIL]"
	exit $vetResult
fi
echo -e "\e[1;42m go vet OK! \e[0m"
#goimports
newpkglist=$(find ./ -type d \
\( -path "./trm/conf" -o -path "./logs" -o -path "./trm/vendor/*" \) \
-a -prune -o -printf "%n %p\n" | grep '^2 '| cut -d " " -f 2)
echo "format go imports ..."
chmod u+x $project_path/build/goimports
notright=$($project_path/build/goimports -l ${newpkglist})
echo $notright
if [ "X$notright" != "X" ]; then
        echo -e "\e[1;31m[Error]: these files mismatch the format of go imports! \e[0m"
        echo "${notright}"
        exit 1
else
        echo -e "\e[1;42m go imports OK! \e[0m"
fi

# 编译
export GODEBUG=netdns=go
CGO_ENABLED=1
go build  -tags netgo --ldflags '-extldflags "-static"'  -a -o tenant-resource-manager trm
result=$?
if [ $result -ne 0 ]; then
	echo "tenant-resource(trm) Build [FAIL]"
	exit $result
fi

#conf
#dos2unix conf/*.conf > /dev/null 2>&1
mkdir -p ${bin_path}
mv ${src_path}/tenant-resource-manager ${bin_path}
cp ${project_path}/build/health_check.sh ${bin_path}
chmod 750 ${bin_path}/health_check.sh
cp ${src_path}/start.sh ${bin_path}
chmod 750 ${bin_path}/start.sh
cp -r ${src_path}/trm/conf ${bin_path}
chmod 600 ${bin_path}/conf/agents.json ${bin_path}/conf/daemon-fuxi.json ${bin_path}/conf/daemon-icagent.json ${bin_path}/conf/*.conf
chmod 600 ${bin_path}/conf/roles/* ${bin_path}/conf/trust/*
cd ${bin_path}
tar zcf ${bin_path}/tenant-resource-manager.tgz ./tenant-resource-manager ./conf ./start.sh ./health_check.sh
cd "$src_path"
rm -rf ${bin_path}/conf
rm -rf ${bin_path}/tenant-resource-manager
rm -rf ${bin_path}/start.sh
rm -rf ${bin_path}/health_check.sh
echo "tenant-resource-manager(trm) Build [ OK ]"

exit 0
