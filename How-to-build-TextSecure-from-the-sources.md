_The following is not yet confirmed and approved content. Please help to improve, if you feel competent._


### Prerequisites

* Android SDK manager
* 'Android Support Repository' (need to be installed via the Android SDK manager)
* JAVA Design Kit (JDK) compiler for example openjdk-devel (JRE alone is not enough)

### build TextSecure
see https://github.com/WhisperSystems/TextSecure/blob/master/BUILDING.md .

```
cd /work
git clone https://github.com/WhisperSystems/TextSecure.git TextSecure
cd /TextSecure

# install Gradle (if is not installed yet) and then execute Gradle
./gradlew build

# if you see an error message
#
# "SDK location not found. Define location with sdk.dir in the local.properties file
# or with an ANDROID_HOME environment variable" ...
#
# ... then download and unzip the Android "ADT Bundle" or "SDK Tools only"
# from http://developer.android.com/sdk/index.html
#
# ... create a file /work/TextSecure/local.properties which points to the sdk subdirectory
# which you unzipped in the previous step
# sdk.dir=<path-to-your>/sdk

# retry the build
./gradlew build

# when you see "Could not find com.android.support:support-v" ...
# ... you have also forgotten to install the support library
# see http://developer.android.com/tools/support-library/setup.html for different methods to install 
# that library, for example you can run "<path-to-your>/sdk/tools/android sdk"

# retry the build
./gradlew build

# when you see "Cannot find System Java Compiler ...." ...
# ... you have also forgotten to install an JAVA compiler (a Java Runtime Environment JRE is not enough)
# then install openjdk-devel for your distribution

# retry the build
./gradlew build

# If you see "BUILD SUCCESSFUL" then locate your apk in
cd /work/TextSecure/build/apk

```
