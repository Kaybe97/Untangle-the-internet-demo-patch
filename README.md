# Untangle the Internet Demo · Cairo progress and cable patch

For **Demo 0.4.15** (Steam Build ID 27562277) identified by the DLL hash below. This patch enables all rack cables and sector trunks, leaves no ports disabled, and lets the counter reach 100%.

## Back up and check the input

1. Close the game. Back up your saves outside the game folder. The default save location is `%USERPROFILE%\AppData\LocalLow\Loudbox Games\Untangle The Internet\UntangleTheInternet\saves`.
2. Open `UntangleTheInternet_Data\Managed` in the game installation. Copy `UntangleTheInternet.Runtime.dll` to a separate backup folder and keep it untouched. Make a second copy in a working folder.
3. Extract the release ZIP into the working folder, or download [UTI-Patch.bsdiff](./UTI-Patch.bsdiff) using **Download raw file** on GitHub. 

| Input | Bytes | SHA-256 |
| --- | ---: | --- |
| Clean DLL | 3,421,696 | `b865bd58d8dc4d6a1a0dc2887484b9294e9c5fd2d90b4bc6fd9ec7ddbf36c980` |

> [!IMPORTANT]
> Stop on any mismatch. Ignore letter case in hashes. BSDIFF40 does not validate the input version. Apply the patch once to a clean DLL.

## Apply the patch

Create an empty folder named `automated` inside the working folder. Choose one method.

- **Browser** — Open [bsdiff-wasm](https://kairi003.github.io/bsdiff-wasm/) and scroll to the lower **bspatch** section. Select the clean working DLL for **OldFile** and `UTI-Patch.bsdiff` for **PatchFile**. Click **run**. Move the download into `automated` and rename it to `UntangleTheInternet.Runtime.dll`. Show file extensions in Windows to check the name.


## Verify and install

From the working folder, check the patched DLL.

The result must be **3,454,464 bytes** with this SHA-256.

```text
6d3cbd621fca397f40f938b23a7363829ecae4ed89b36b6dac094ded06102647
```

If either value differs, leave the installed DLL untouched and recheck both inputs. Otherwise, with the game closed, copy the verified DLL from `automated` into `UntangleTheInternet_Data\Managed`, replacing the original.

## Roll back

Close the game and restore the backed-up original DLL and pre-patch saves. Check the restored DLL against the clean hash above. Keep saves from different cable layouts separate.

## Verification scope

The binary patch and the [manual hex edits](./Manual-verification.md) produce identical DLLs.
