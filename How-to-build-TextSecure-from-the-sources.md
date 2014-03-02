_The following is not yet confirmed and approved content. Please help to improve, if you feel competent._


### Prerequisites

* Android SDK manager
* Ensure the 'Android Support Repository' is installed from the Android SDK manager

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

```
