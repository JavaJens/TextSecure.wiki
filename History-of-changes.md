_Checksums are indicated for those downloading from other sources e.g. http://apps.evozi.com/apk-downloader/?id=org.thoughtcrime.securesms_

#### 2.0.8 (20140411)
* Bug fix for problem with abnormal passphrase prompt

**These checksums are not verified yet!**
```
#gpg --print-md * org.thoughtcrime.securesms.apk

org.thoughtcrime.securesms.apk:    MD5 = AD 5A 4F 68 AE A4 59 56  57 2F 93 15 91
                                         A9 16 FD
org.thoughtcrime.securesms.apk:   SHA1 = 593C 56D1 C27A A2C5 2CCE  45DC EAFB
                                         CCCC 34FC 29E1
org.thoughtcrime.securesms.apk: RMD160 = 1346 7917 1262 28DB 689A  8CC6 4DBB
                                         070B 80D2 078D
org.thoughtcrime.securesms.apk: SHA224 = 1EAC3DDB F57577C1 9C9DD30B 785FCDD8
                                         72107F9D C4546353 8A78579D
org.thoughtcrime.securesms.apk: SHA256 = 72DC4098 60811997 052235B2 5E524E49
                                         0FC2263C 95551545 F7494E7E D83903E3
org.thoughtcrime.securesms.apk: SHA384 = 240539F3 88E94D52 F89DDE77 B0B3FCDE
                                         6906C651 0C2D375E 33A3D3E6 3F3084AE
                                         964DD786 52916AAC 44188ACE AAEC0405
org.thoughtcrime.securesms.apk: SHA512 = 162B7BC2 8DB1B5EF 2E007981 7F6B1A9F
                                         F0F27812 67F7E7C6 FA535595 DBA7A1DF
                                         92763A33 4EA4B5B6 B426068E 5F9C5A51
                                         BA50ED4B 377D61BD 4E6BFD06 98A044CD
```


#### 2.0.7 (20140411)
* Display sent date instead of received date in message timestamp.
* Blacklist rotated SSL certificate as a heartbleed precaution.
* Fix bug with group avatar occasionally disappearing.
* Add new sharing UI.
```
# gpg --print-md * org.thoughtcrime.securesms.apk

org.thoughtcrime.securesms.apk:    MD5 = 42 8B A7 9E 15 25 E8 1B  76 C9 E0 DA 0C
                                         02 47 3B
org.thoughtcrime.securesms.apk:   SHA1 = F3C6 2BE5 750D 5D58 7932  A139 3228
                                         0C13 7C3F 6136
org.thoughtcrime.securesms.apk: RMD160 = 6C41 0DA8 1797 1F23 1F6A  AD75 39EE
                                         948A 3C60 0243
org.thoughtcrime.securesms.apk: SHA224 = 1AA89B16 1C326E04 65A963B1 C82272B8
                                         1E80D26F 05AB9733 C4111247
org.thoughtcrime.securesms.apk: SHA256 = 84E080BF F08EABB8 E7EA61AE AD758CCC
                                         F3D0A430 7D1EF7B4 B448EF7E 412FFE01
org.thoughtcrime.securesms.apk: SHA384 = 856160B8 528FC1FD 4545908E 3C5EE663
                                         98174E0C C338918F F1CA40E0 AA756239
                                         F13EDEA2 D6FAC700 AF21E3CB 713C7BB4
org.thoughtcrime.securesms.apk: SHA512 = 915F29BF 926DA6E6 834D1ED1 A0377027
                                         29B7CB9A 9D349642 77FEEE2C CA316725
                                         32E588E4 23892275 B01545DA 7C584358
                                         4C88EF70 C8564BEC 9444AB58 2DECC30C
```

#### 2.0.6 (20140404)
```
Filename org.thoughtcrime.securesms.apk
MD5  e6f22b00e58269426f2397a239eb8903
SHA1 ed31f8c13b3eb7c91588d207ee3fd7eb922822c9
```
 * Fixes to eliminate 'bad encrypted message' error.
 * Improved contact selection dialog.
 * The send icon displays type of message (push/sms) to be sent.
 * Fix group avatar selection bug present on some devices.
 * Smooth scrolling enhancements.
 * User interface for unencrypted fallback cases
 * Several small bugfixes

#### 2.0.5 (20140314)
 * More precise controls for specifying under what conditions SMS/MMS messages are used.
 * Fix for larger font sizes.
 * Fix for using correct locale.
 * Fix for getting a copy of outgoing messages sent to MMS groups.
 * Allow for no LED notification light.
 * Fix bug where push messages weren't resending when connectivity returned in some situations.

#### 2.0.4 (20140304)
 * Fix bug for messages that get stuck in "Decrypting..." with no passphrase set.
 * Fix bug that prevented directory from updating.
 * Fix bug where messages wouldn't be received if swiped from recent apps list.
 * Add option to refresh push contacts from contact list.
 * Add option to allow screenshots.
 * Don't show incoming plaintext SMS messages when not set as default SMS on KitKat+.
 * Modern alert dialogs for ICS+.
 * UI polish.

#### 1.0.6 (20131207)
 * Display notifications for encrypted messages even when not default messaging app on KitKat+.
 * Fix for MMS messages that could get dropped on KitKat in some cases.
 * Minor style adjustments and improvements.

#### 1.0.5 (20131203)
 * Fix for long multipart messages that failed to send on some third party ROMs like Cyanogen.
 * Fix for bug where some SMS messages were not delivered on some KitKat devices when default.

#### 1.0.4 (20131203)
 * Fix for duplicate MMS messages in KitKat.
