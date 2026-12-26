CLIENT MANAGER - app Android (WebView, offline, nessun permesso)

Come ottenere l'APK
A) Android Studio: File > Open > cartella ClientManager > attendere la sync >
   Build > Build Bundle(s)/APK(s) > Build APK(s).
   File: app/build/outputs/apk/debug/app-debug.apk
B) Da riga di comando (con Android SDK + Gradle 8.7): gradle assembleDebug
C) GitHub: caricare la cartella in un repository privato > Actions > "Build APK" > Run workflow,
   poi scaricare l'artefatto "ClientManager-apk".

Installazione sul telefono: copiare l'APK, aprirlo e consentire "Installa app sconosciute".
Export: Impostazioni > Esporta in Excel / JSON -> file salvato nella cartella Download.
Il file app/src/main/assets/index.html e' l'intera app (utilizzabile anche da solo in un browser).
