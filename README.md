<p align="center">
  <img src="./assets/banner.png" alt="aosPB - Project Banner" width="100%" />
</p>

<h1 align="center">aosPB - Project</h1>

<p align="center">
  <strong>Clean, minimal Android 17 built on top of LineageOS.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-17-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 17" />
  <img src="https://img.shields.io/badge/Base-LineageOS%2024.0-167C80?style=for-the-badge&logo=lineageos&logoColor=white" alt="LineageOS 24.0 Base" />
  <img src="https://img.shields.io/badge/Branch-17.0-0078D4?style=for-the-badge&logo=git&logoColor=white" alt="Branch 17.0" />
  <a href="https://sourceforge.net/projects/aospb-project/files/">
    <img src="https://img.shields.io/badge/Downloads-SourceForge-FF6600?style=for-the-badge&logo=sourceforge&logoColor=white" alt="SourceForge Downloads" />
  </a>
</p>

---

## Getting Started

To get started with **aosPB**, you should be familiar with [Source Control Tools (Git & Repo)](https://source.android.com/docs/setup/create/coding-tasks).

### 1. Set Up the Build Environment

Run Akhil Narang's environment setup script on a supported Linux distribution (Ubuntu / Debian / Arch):

```bash
bash <(curl -sL [https://raw.githubusercontent.com/akhilnarang/scripts/master/setup/android_build_env.sh](https://raw.githubusercontent.com/akhilnarang/scripts/master/setup/android_build_env.sh))
```

---

### 2. Initialize & Sync the Source

Create a working directory and move into it:

```bash
mkdir aospb && cd aospb
```

Initialize your local repository using the **aosPB 17.0** manifest:

```bash
repo init -u https://github.com/aospb-staging/manifest.git -b 17.0 --git-lfs
```

Alternatively, if you have limited network bandwidth or disk space (shallow clone):

```bash
repo init --depth=1 -u https://github.com/aospb-staging/manifest.git -b 17.0 --git-lfs
```

Sync the source tree:

```bash
# -j# controls parallel download threads (lower it if you hit sync errors)
repo sync -c --force-sync --no-clone-bundle --no-tags -j$(nproc --all)
```

---

### 3. Build aosPB

Set up the build environment:

```bash
source build/envsetup.sh
```

Prepare your device tree (replace `<device_codename>` with your device's codename):

```bash
breakfast <device_codename>
```

Start the build:

```bash
brunch <device_codename>
```

> [!NOTE]
> By default, the build type is `userdebug` on LineageOS bases (or `user` once configured in your release setup). Swap `aospb-staging` for `aosPB-Project` in `repo init` when moving out of staging.

---

## Credits

* **[LineageOS](https://github.com/LineageOS)** — Base source, device bring-up infrastructure, and upstream maintenance.
