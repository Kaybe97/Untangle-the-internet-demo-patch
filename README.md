# Untangle the Internet Demo · Cairo progress and cable patch

This guide covers **Demo 0.4.14** - Steam Build ID 27552270

> [!IMPORTANT]
> **I strongly recommend using the automated patch for installation.** It applies all changes in one step, including the 32,768-byte cable table and padding. A single misplaced byte in a manual edit can prevent the game from loading. Start with a clean Windows demo DLL and verify both hashes below.

## Back up the game and check the DLL

1. Close the game and back up your saves. The default save folder is `%USERPROFILE%\AppData\LocalLow\Loudbox Games\Untangle The Internet\UntangleTheInternet\saves`.
2. In the game installation folder, open `UntangleTheInternet_Data\Managed`. Copy `UntangleTheInternet.Runtime.dll` into a working folder. Keep another untouched copy in a separate backup folder outside the game.

The clean DLL must be **3,421,696 bytes** and have this SHA-256.

```text
fe9448af9a23f16fb29cdfc4b6961a2d0d0f952c90173ad038c815f4ef02ca62
```

> [!IMPORTANT]
> Stop if either value differs. Ignore capitalization when comparing hashes. The same version label can appear on different DLLs.

## Apply the automated patch

1. Open [UTI-Patch.bsdiff](./UTI-Patch.bsdiff) on GitHub and click **Download raw file**, or use the file from the extracted release. Check that it is **8,628 bytes**.
2. Open [bsdiff-wasm](https://kairi003.github.io/bsdiff-wasm/) and scroll to **bspatch**, the lower section. The upper **bsdiff** section creates patches.
3. For **OldFile**, select the clean working copy of `UntangleTheInternet.Runtime.dll`. For **PatchFile**, select `UTI-Patch.bsdiff`.
4. Click **run** in the **bspatch** section. Move the downloaded DLL to a separate output folder and rename it to `UntangleTheInternet.Runtime.dll`. Make sure Windows shows file extensions.

## Verify the patched DLL

The patched DLL must be **3,454,464 bytes** and have this SHA-256.

```text
a776a7529d6e9a119014db1c4feec25ac8ba03efc5a5a7b8cbb6d829c7d02000
```

If either value differs, leave the installed DLL untouched. Check that you downloaded the raw 8,628-byte patch and used the correct **OldFile**. Start again with a clean copy.

## Install or restore

With the game closed, copy the verified DLL into `UntangleTheInternet_Data\Managed`, replacing the file of the same name. Start a fresh solo slot. Check that you can connect cables beyond the first row of each sector and continue past 301 connections.

To undo the patch, close the game, restore the original DLL from your backup and use your pre-patch saves.

## Optional verification

The [HexEd.it verification guide](./Manual-verification.md) documents every byte change for anyone who wants to audit the automated patch or attempt a manual installation (not recommended). Do not apply the edits to the patched DLL.
