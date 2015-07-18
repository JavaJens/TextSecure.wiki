Building Websockets Reborn
=============================

1) Install android studio and use the android SDK manager to download the various libraries. You will need at least these to build properly:

    Android SDK Tools, Android SDK Platform-tools, Android SDK Build-tools, 
    the SDK Platform for the latest version of android (right now 5.1.1),
    Android Support Repository, Android Support Library, and the Google Repository
2) Clone the repo and switch to the reborn branch:

    git clone https://github.com/JavaJens/TextSecure.git
    cd TextSecure
    git checkout feature/websocket-reborn

3) Clone the modified version of libtextsecure-java, and build it, so that it can be used as a dependency in the build process for textsecure.

    cd ..
    git clone https://github.com/JavaJens/libtextsecure-java.git
    cd libtextsecure-java
    git checkout fix/maven_local
    ./gradlew tasks installArchives

4) Run android studio and open textsecure as a project, then go to build -> Generate Signed APK... You will have to make a keystore (as long as your doing this just for yourself, go ahead and fill it with whatever info). You'll probably want "Production" and "WS" for your build options.
(If you don't want to have to install android-studio, you'll want to do something like ``./gradlew assembleStagingWebsockets`` and you may have to use java from the command line to sign the apk separately)

5) sideload onto your phone and enjoy :)