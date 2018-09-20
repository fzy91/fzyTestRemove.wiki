#!/bin/bash
mkdir -p /var/paas/sys/log/trm-apiserver
touch /var/paas/sys/log/trm-apiserver/trm-apiserver.log

root_path=$(cd "$(dirname "$0")"; pwd)
project_path=${root_path%/*}
src_path="${project_path}/src"
bin_path="${project_path}/bin"

if [ ! -d "$src_path" ]; then
	echo "Can't found source path: $src_path"
	exit 1
fi

if [ ! -d "${project_path}/src/github.com" ]; then
    mkdir -p ${project_path}/src/github.com
    #beego
    cp -r ${project_path}/vendor/github.com/astaxie ${project_path}/src/github.com/
    #go-mysql-driver
    cp -r ${project_path}/vendor/github.com/go-sql-driver ${project_path}/src/github.com/
    #onsi
    cp -r ${project_path}/vendor/github.com/onsi ${project_path}/src/github.com/
fi

if [ ! -d "${project_path}/src/code.huawei.com" ]; then
    mkdir -p ${project_path}/src/code.huawei.com
    #cbb_adapt
    cp -r ${project_path}/vendor/code.huawei.com/gopkgs ${project_path}/src/code.huawei.com/
    cp ${project_path}/src/code.huawei.com/gopkgs/cbb_adapt/bin/libaes_crypto.so ${project_path}/src/code.huawei.com
    #audit_log
    cp -r ${project_path}/vendor/code.huawei.com/auditlog ${project_path}/src/
fi

export CGO_LDFLAGS=-L${project_path}/src/code.huawei.com
export LD_LIBRARY_PATH=${project_path}/src/code.huawei.com

# GOPATH
export GOPATH=${project_path}

cd "$src_path"
# 检查gofmt
pkglist=$(find ./ -type d \
\( -path "./trm/conf" -o -path "./trm/vendor/*" -o -path "./logs" -o -path "./github.com/gopkg.in" -o -path "./github.com" -o -path "./code.huawei.com/*" -o -path "./auditlog/*" -o -path "./paas_lager/*" \) \
-a -prune -o -printf "%n %p\n" | grep '^2 '| cut -d " " -f 2)
notfmt=$(gofmt -l ${pkglist})
if [[ -n $notfmt ]]
then
	echo -e "\e[1;31m[Error]: these files not go fmt! \e[0m"
	echo "${notfmt}"
	exit 1
else
	echo -e "\e[1;42m go fmt OK! \e[0m" 
fi

# 执行govet
go tool vet ${pkglist}
vetResult=$?
if [ $vetResult -ne 0 ]; then
	echo "go vet [FAIL]"
	exit $vetResult
else
	echo -e "\e[1;42m go vet OK! \e[0m"
fi

# 执行goimports
newpkglist=$(find ./ -type d \
\( -path "./trm/conf" -o -path "./trm/vendor/*" -o -path "./logs" -o -path "./github.com/*"  -o -path "./code.huawei.com/*" -o -path "./auditlog/*" -o -path "./paas_lager/*" \) \
-a -prune -o -printf "%n %p\n" | grep '^2 '| cut -d " " -f 2)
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

# 执行UT
for path in {"controllers/ability","controllers/clusters","controllers/domains","controllers/projects","controllers/quotas","controllers/secrets","filters/authorization","filters"}
do
    cd "${src_path}/trm/${path}"
    go test -v -cover
done
