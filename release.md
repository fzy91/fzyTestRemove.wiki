#!/bin/bash

if [ "$#" -ne 5 ]; then
    echo "Please input euleros image tag and tenant-resource-manager image tag servicestage version (2.0 or 2.1)as arguments.e.g: releash.sh 2.2.5 1.7.18 2.0 or 2.2.3 1.7.18 2.1"
    exit -1
fi

#prepare
BUILDDIR=$(cd $(dirname "$0") && pwd -P)
BIN=$BUILDDIR/../bin
BASEDIR=$BUILDDIR/..
SRC_PATH=$BASEDIR/src
BASEIIMAGEDIR=$BASEDIR/deploy/images
PREFIX="tenant-resource-manager"
BASE_PATH="$BUILDDIR/$PREFIX"
PACKAGE_PATH="${BASE_PATH}/trm-apiserver"
PROJECTNAME="TRM-$2"
EULEROSTAG="$1"
TAG="$2"
SVCSTG_VERSION="$3"

SOLUTION_URL="$4"
SOLUTION_BRANCH="$5"
#BRANCH="$6"
#BRANCH_DIR=$BIN/$BRANCH

#mkdir -p $BRANCH_DIR

cd $BASEDIR
 git clone -b $SOLUTION_BRANCH $SOLUTION_URL
cd -


rm -rf $SRC_PATH/trm/conf
cp -r $BASEDIR/trm-versionctrl/conf $SRC_PATH/trm/conf
#compile
bash $BUILDDIR/build.sh
if [ ! -f $BIN/${PREFIX}.tgz ]; then
	echo "Compile ${PREFIX} failed!"
	exit 1
fi

if [ $(docker images | grep ${PREFIX} | wc -l) != 0 ]; then
	 while read -r line ; do
        res=$line
        image_id=`echo $res | awk '{print $3}'`
        docker rmi -f $image_id
    done < <(docker images | grep tenant-resource-manager)
fi

#load base euleros image if not exist
#CI上的euleros包太老，不能直接使用，先通过加载本地的包进行规避
#if [ $(docker images | grep "euleros" | grep ${EULEROSTAG} | wc -l) -eq 0 ]; then
    echo "Loading euleros-${EULEROSTAG} for base image..."
    docker load < $BASEIIMAGEDIR/${SVCSTG_VERSION}/euleros-${EULEROSTAG}.tar
#fi

#Make image
cd $BUILDDIR/version_public
cp svc_route.cfg  ./$SVCSTG_VERSION/
mv $BIN/${PREFIX}.tgz  ./$SVCSTG_VERSION/
sed -i "s|{{BASE_IMAGE}}|euleros:${EULEROSTAG}|g" ./$SVCSTG_VERSION/Dockerfile
docker build -t ${PREFIX}:${TAG} ./$SVCSTG_VERSION
if [ $? -ne 0 ]; then
	echo "Docker build failed!"
	exit 2
fi

#rm libaes_crypto.so libcrypto.so.1.0.0

#Save image
mkdir -p $BUILDDIR/$PREFIX/images

if [ $SVCSTG_VERSION == 2.1 ]; then
    cp -r $BASEDIR/trm-versionctrl/charts/trm-apiserver ${BASE_PATH}
    cp -r $BASEDIR/trm-versionctrl/blueprints/trm/blueprint.yaml ${BASE_PATH}
    cp -r $BASEDIR/trm-versionctrl/blueprints/trm/upgrade.yaml ${BASE_PATH}
else
    cp -r $BUILDDIR/../deploy/trm-apiserver ${BASE_PATH}
    cp -r $BUILDDIR/../deploy/blueprints/blueprint.yaml ${BASE_PATH}
fi
#replace tag version into values.yaml and Chart.yaml
sed -i "s|{{IMAGE_VERSION}}|${TAG}|g" ${BASE_PATH}/blueprint.yaml
sed -i "s|{{TEMPLATE_VERSION}}|${TAG}|g" ${BASE_PATH}/upgrade.yaml
sed -i "s|{{BASE_IMAGE_VERSION}}|${EULEROSTAG}|g" ${BASE_PATH}/blueprint.yaml
sed -i "s|{{IMAGE_VERSION}}|${TAG}|g" ${PACKAGE_PATH}/Chart.yaml
sed -i "s|{{IMAGE_VERSION}}|${TAG}|g" ${PACKAGE_PATH}/values.yaml
sed -i "s|{{BASE_IMAGE_VERSION}}|${EULEROSTAG}|g" ${PACKAGE_PATH}/values.yaml
sed -i "s|{{SVCSTG_VERSION}}|${SVCSTG_VERSION}|g" ${PACKAGE_PATH}/values.yaml
if [ $SVCSTG_VERSION != 2.0 ]; then
           sed -i "s|cluster_mode_dynamic_param|cluster_mode|g" ${BASE_PATH}/blueprint.yaml
fi

docker save -o $BUILDDIR/$PREFIX/images/${PREFIX}-${TAG}.tar ${PREFIX}:${TAG}

if [ $? -ne 0 ] || [ ! -f  $BUILDDIR/$PREFIX/images/${PREFIX}-${TAG}.tar ]; then
	echo "Docker save image failded!"
	exit 3
fi

pushd $BUILDDIR

mv $PREFIX $PROJECTNAME
pushd $PROJECTNAME
mkdir charts blueprints
tar zcf charts/trm-apiserver-${TAG}.tgz trm-apiserver
if [ $SVCSTG_VERSION == 2.0 ]; then
    tar zcf blueprints/TOSCA-trm-${TAG}.tgz blueprint.yaml
else
    cp blueprint.yaml blueprints/
    cp upgrade.yaml   blueprints/
fi
rm -rf blueprint.yaml upgrade.yaml trm-apiserver
#zip $BRANCH_DIR/${PROJECTNAME}.zip -r *
zip $BIN/${PROJECTNAME}.zip -r *
popd
rm -rf 
rm -rf $BUILDDIR/version_public/$SVCSTG_VERSION/svc_route.cfg
rm -rf $BIN/$PREFIX
rm -rf $BIN/conf
rm -rf $PROJECTNAME
rm -rf $BASEDIR/trm-versionctrl
popd

exit 0
