# Installation

```
# Make a directory in which you want all the products to be installed and let this shell script go from that working directory...

echo ">>>>>>>>>>>>>>>>>>>>>>>>>"
echo ">>>>>>>>>>> SETTING UP!  "
echo ">>>>>>>>>>>>>>>>>>>>>>>>>"
# Setup FNAL software environment. Probbly don't need the ICARUS one here, but anyway...
source /cvmfs/icarus.opensciencegrid.org/products/icarus/setup_icarus.sh

# Some of the dependencies we already can get from ups packages at FNAL: this will put us in an okay state for cmake, gcc, and ROOT
setup root v6_26_06b -q e20:p3913:prof
setup cmake v3_25_2

# We'll need to build the GUNDAM-required JSON-CPP and YAML-CPP stuff, along with GUNDAM itself
export GUNDAM_DIR=$PWD

export INSTALL_DIR="$GUNDAM_DIR/Install/"
export BUILD_DIR="$GUNDAM_DIR/Build/"
export REPO_DIR="$GUNDAM_DIR/Repositories/"

mkdir -p $INSTALL_DIR
mkdir -p $BUILD_DIR
mkdir -p $REPO_DIR

mkdir -p $BUILD_DIR/json
mkdir -p $BUILD_DIR/yaml-cpp
mkdir -p $BUILD_DIR/gundam

mkdir -p $INSTALL_DIR/json
mkdir -p $INSTALL_DIR/yaml-cpp
mkdir -p $INSTALL_DIR/gundam

# Check out the needed packages and for GUNDAM get the latest release
cd $REPO_DIR

git clone https://github.com/nlohmann/json.git
git clone https://github.com/jbeder/yaml-cpp.git
git clone https://github.com/gundam-organization/gundam.git

cd $REPO_DIR/gundam/
./update.sh -v 1.9.0

echo ">>>>>>>>>>>>>>>>>>>>>>>>>"
echo ">>>>>>>>>>> BUILDING DIRS"
echo ">>>>>>>>>>>>>>>>>>>>>>>>>"
# Build the directories
echo ">>>>>>>>>>> JSON CPP!"
cd $BUILD_DIR/json/
cmake -DCMAKE_INSTALL_PREFIX:PATH=$INSTALL_DIR/json $REPO_DIR/json/.
make -j 4 install

echo ">>>>>>>>>>> YAML CPP!"
cd $BUILD_DIR/yaml-cpp/
cmake -DCMAKE_INSTALL_PREFIX:PATH=$INSTALL_DIR/yaml-cpp -DYAML_BUILD_SHARED_LIBS=on $REPO_DIR/yaml-cpp/.
make -j 4 install

echo ">>>>>>>>>>> GUNDAM!"
cd $BUILD_DIR/gundam/
export CMAKE_PREFIX_PATH=$CMAKE_PREFIX_PATH:${INSTALL_DIR}/yaml-cpp/
export CMAKE_PREFIX_PATH=$CMAKE_PREFIX_PATH:${INSTALL_DIR}/json/
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:${INSTALL_DIR}/yaml-cpp/lib64/
export LIBRARY_PATH=$LIBRARY_PATH:${INSTALL_DIR}/yaml-cpp/lib64/
cmake -DCMAKE_INSTALL_PREFIX:PATH=$INSTALL_DIR/gundam -D CMAKE_BUILD_TYPE=Release $REPO_DIR/gundam/.
make -j 4 install

# Finalize setup
export PATH="$INSTALL_DIR/gundam/bin:$PATH"
export LD_LIBRARY_PATH="$INSTALL_DIR/gundam/lib:$LD_LIBRARY_PATH"
```