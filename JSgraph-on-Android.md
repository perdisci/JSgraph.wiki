# Downloading JSgraph
* Download the `JSgraph_Android` APK [here]().
* Use the same `devtools_client.py` as for the Linux version of JSgraph

# Running JSgraph on Android
* Connect your Android device to your PC
* Install ChromeShell to the device: 

  `./build/android/adb_install_apk.py --apk JSgraph_Android.apk`
* Start chrome_shell on the device:

  `. build/android/envsetup.sh`

  `./build/android/adb_run_content_shell URL_TO_VISIT`
* Setup port forwarding to `content_shell`'s `devtools`.

  `adb forward tcp:54321 localabstract:content_shell_devtools_remote`
* Start JSgraph's `devtools_client` and following the same steps listed in [Running JSgraph](https://github.com/perdisci/JSgraph/wiki/Download-and-Run-JSgraph's-binaries#running-jsgraph)

* Get JSgraph's audit log from `DIR_ANDROID_EXTERNAL_STORAGE/Download/jscapsule_logs`

* Use script to do backward and forward tracking following the same steps listed in [Abstracting JSgraph's Audit Log](https://github.com/perdisci/JSgraph/wiki/Download-and-Run-JSgraph's-binaries#abstracting-jsgraphs-audit-log)