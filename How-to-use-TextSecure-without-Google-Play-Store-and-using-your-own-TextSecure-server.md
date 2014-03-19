This page tries to give some answers to questions like

> Is there any possibility of WhisperSys running an F-Droid repository the way GuardianProject does? It would be awesome to have automatic updating on a phone that has no GApps.

> Is there any way to enable push messaging on a phone without gapps? I'm running cyanogenmod, which has integrated WhisperPush, but TextSecure insists that I need to have the Play Store installed in order to enable push messaging.


#### without Google Play Store

See [this](http://support.whispersystems.org/customer/portal/articles/1476204-why-do-i-need-google-play-installed-to-use-textsecure-on-android) answer regarding the use _without Google Play Store_.


#### using your own server
* see also https://github.com/WhisperSystems/TextSecure-Server/issues/5
* The server code repository is [here](https://github.com/WhisperSystems/TextSecure-Server).

To setup your own server a few things are required on your machine:

1. Java JDK
2. Redis
3. Memcached
4. PostgreSQL (or possibly any other SQL Server)

Furthermore Accounts with Gcm, Amazon S3 and Twilio are required, but can be made optional with few changes in the code.

Once the requirements are installed, continue with the following:

1. git clone https://github.com/WhisperSystems/TextSecure-Server.git
2. cd into the TextSecure-Server directory
3. cp config/sample.yml local.yml
4. edit the local.yml with your details
5. then say `mvn package; java -jar PATH-TO-JAR server local.yml`

This will start the server.
