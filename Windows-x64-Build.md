```bash
#
# Windows x64
#
# Requirements:
#   Git for Windows
#   CMake for WIndows
#   Visual Stdio 2017 (Windows 10 SDK, C++ Support)
#   Python 2.7 added to PATH
#   JDK 8 added to PATH
#

mkdir JCEF2018 && cd JCEF2018
git clone https://bitbucket.org/chromiumembedded/java-cef.git src && cd src

# Modify sources
find ./java -type f -exec sed -i 's/ protected / public /g' {} +
find ./java -type f -exec sed -i 's/ private / public /g' {} +
find ./java -type f -exec sed -i 's/ final /  /g' {} +

    # Modification fixes
    rm -rf ./java/tests
    find ./java -type f -exec sed -i 's/public TransitionFlags(/TransitionFlags(/g' {} +
    find ./java -type f -exec sed -i 's/public TransitionType(/TransitionType(/g' {} +

# Build natives
mkdir jcef_build && cd jcef_build
cmake -G "Visual Studio 15 Win64" ..

# Open jcef.sln in Visual Studio 2017
# - Select Build > Configuration Manager and change the "Active solution configuration" to "Release"
# - Select Build > Build Solution.
cd ../tools/

    # Modification fixes
    find ./compile.bat -type f -exec sed -i 's/ java\/tests\/detailed\/\*.java java\/tests\/simple\/\*.java /  /g' {} +

./compile.bat win64

# Create binary distrib
./make_distrib.bat win64

cd ../..
mkdir win64

cd src/binary_distrib/win64/bin
jar -cvf jcef-win64.jar *.jar

# Move output
cd ../../../../
cp src/binary_distrib/win64/bin/jcef-win64.jar win64/jcef-win64.jar
cp -r src/binary_distrib/win64/bin/lib/win64 win64/natives
mkdir -p win64/src/org && cp -r src/java/org win64/src/org

```