## Welcome to the Soot-Privacy-Application wiki!

# Objective
The purpose of this project is to develop a real-time analysis tool for Android capable of monitoring and reporting data use for a an existing application on a user's phone. For example, your Facebook App would obviously need access to the internet via cellular or WiFi, but how often is it sending data to a server and what data? Although you may have granted access to the contacts on your phone, when and why does it access them? Is this access consistent with user expectations?

# Structure
This application will initially be based on the Soot framework, incorporated into an application that a user can install on her phone.

# Work in progress

Phillip contributions:
-Compile an android app capable of running the Soot framework on an appropriate (.apk) input file

Marko's contributions:
-Soot analysis to trace data paths for vulnerable user data

List of API Classes that we want to intercept/analyze

Interfaces:
android.bluetooth (bluetooth)
android.net.wifi (Wifi)
android.location (GPS)

Filesystem:
Internal/external storage
android.database

Other:
Contacts?
android.telephony (phone, messages)
android.hardware (biometrics, fingerprint, usb, input..)
android.media (audio record,)



TODO:
-initially limit our anlysis to the "big API" calls that could clearly cause privacy concerns, but eventually enumerate
exhaustively all API calls that could violate privacy
-Is there a paper or other work that performs a security audit or analysis that would list all the APIs we'd care about?
-Incorporate nice interface in android app that can import existing (installed) .apks for analysis
