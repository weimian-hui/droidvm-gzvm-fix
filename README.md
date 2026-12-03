# DroidVM gzvm-fix

Builds [DroidVM](https://github.com/Droid-VM/DroidVM) (GPL-3.0) from upstream
with a one-line fix so its setup virtualization check recognises `/dev/gzvm`.

## Why

On some devices (e.g. vivo X200s, Dimensity 9400+, Android 17, temporary
KernelSU root) `/dev/gzvm` exists, but DroidVM reports "未找到虚拟化支持"
(no virtualization support). Its check,
`VMHypervisor.isSupported()`, only runs `test -e /dev/gzvm` through a
root shell (libsu); that shell probe fails on these devices even though the
node is present.

## The fix

`droidvm-gzvm-fix.patch` adds a direct file check that needs no root shell:

```java
public boolean isSupported() {
    return devicePath == null
        || new java.io.File(devicePath).exists()
        || shellCheckExists(devicePath);
}
```

That is the only source change. Package name, app ID and everything else
are untouched.

## Build

Pushing to `main` (or manual dispatch) runs
`.github/workflows/build.yml`: it clones upstream with submodules,
applies the patch, builds the debug APK (`./gradlew assembleDebug`) and
publishes it as a pre-release tagged `gzvm-fix` in this repo.

## Install

- The APK is **debug-signed**, so uninstall the official DroidVM first
  (different signature), then install this APK.
- Activate temporary KernelSU root **before** opening DroidVM and grant
  root when it asks. The setup check should now show GenieZone
  (`/dev/gzvm`) as supported.
- Root is still required to actually launch VMs (crosvm/QEMU run as
  root); the patch only fixes detection.
