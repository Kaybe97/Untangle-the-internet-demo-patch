# Demo Version 0.4.12 renders the 0.4.11 patch obsolete

0.4.12 version of the demo has restored the cables for sector 2-5. Only a minor patch to the UntangleTheInternet.Runtime.dll in UntangleTheInternet_Data/Managed needs to be made in a hex editor.

Navigate to offset 0000D210

Find the following four bytes: `9A 99 19 3E`
Overwrite them with: `00 00 80 3F`

## Untangle the Internet Demo · Cairo progress and cable patch

This guide covers **Demo 0.4.11** - Steam Build ID 27509327

Both methods use your own copy of the game and a desktop browser.

Use either method below. Both produce the same DLL. 

- [Method A · Apply the BSDIFF patch](#method-a) is the quickest option. Download the [326-byte patch](./UTI-Patch.bsdiff) and use bsdiff-wasm.
- [Method B · Edit six byte ranges in HexEd.it](#method-b) requires no patch download.

> [!IMPORTANT]
> Check the original SHA-256 before editing. The offsets apply to one specific DLL. A different build can have the same filename or version label.

## Back up the game and check the dll

1. Close the game and back up your saves. The default save folder is `%USERPROFILE%\AppData\LocalLow\Loudbox Games\Untangle The Internet\UntangleTheInternet\saves`.
2. From the game installation folder, open `UntangleTheInternet_Data\Managed`.
3. Copy `UntangleTheInternet.Runtime.dll` to a working folder. Keep an untouched backup in a separate folder outside the game.

The original file must be **3,371,520 bytes**. Compare the entire hash below, ignoring capitalization. Stop if it differs.

```text
128fc7ffe9bb140461ac65c8814deb7eff0179c8009ba529178a10f6c6804caa
```

<a id="method-a"></a>
## Method A · Apply the BSDIFF patch

1. Either download the current release's source code files, or open [UTI-Patch.bsdiff](./UTI-Patch.bsdiff) on GitHub and click **Download raw file**. The patch is **326 bytes**.
2. Open [bsdiff-wasm](https://kairi003.github.io/bsdiff-wasm/) and scroll to **bspatch**, the lower section. The upper **bsdiff** section creates a patch.
3. In **OldFile**, select your clean working copy of `UntangleTheInternet.Runtime.dll`.
4. In **PatchFile**, select `UTI-Patch.bsdiff`. Click **run** in the **bspatch** section.
5. Move the downloaded `UntangleTheInternet.Runtime.patched.dll` to a separate output folder. Rename it to `UntangleTheInternet.Runtime.dll`.

<a id="method-b"></a>
## Method B · Edit six byte ranges in HexEd.it

Go to [HexEd.it](https://hexed.it/) in a desktop browser, click **Open file**, and select the working copy. Keep this guide open in a second tab.

Repeat these steps for **each of the six edits** below.

1. Press **Ctrl+G** to focus **Go to**. Enter the **Start** address, including `0x`, and press **Enter**. The prefix tells HexEd.it to read the address as hexadecimal.
2. Check **Current Address** and compare the bytes starting there with the entire **Original** block. Read across rows as needed. If anything differs, stop and recheck the address and original hash.
3. On GitHub, click the copy button on the **Replacement** block. Return to HexEd.it with the cursor on the first byte of the range. If the **Go to** field still has focus, click that byte in the hex grid. No range selection is needed.
4. Press **Ctrl+V**. In **Insert clipboard data**, choose **Overwrite the bytes at the cursor position** and **Hexadecimal Values**. Confirm the dialog. For the final single byte, you can also type `16` directly over `17` in the hex grid.
5. Check the edited bytes against the replacement before going to the next address. Line breaks in a block are for readability. Copy the whole block in one go.

> [!WARNING]
> Inserting bytes shifts every later address and can break the DLL. If the file size changes, undo the edit or reopen the clean copy. Apply all six edits before playing. The threshold change alone leaves too few playable cables to finish.

See the [HexEd.it keyboard shortcuts](https://hexed.it/help/shortcuts.html) for navigation and undo.

### Six overwrite ranges

All addresses are absolute offsets from the beginning of the file. Each end address includes the last byte to overwrite.

#### 1. Set the finish multiplier to 1.0

Start `0x0000D210` · End `0x0000D213` inclusive · 4 bytes

**Original** · Check these bytes in the editor.

```text
9A 99 19 3E
```

**Replacement** · Copy this block.

```text
00 00 80 3F
```

#### 2. Read cable pairs using each sector’s port offset

Start `0x00089A62` · End `0x00089AA2` inclusive · 65 bytes

**Original** · Check these bytes in the editor.

```text
06 8E 69 19 5B 0B 16 13 07 38 08 01 00 00 02 7B
50 14 00 04 06 11 07 19 5A 94 6F 16 05 00 0A 13
08 02 7B 50 14 00 04 06 11 07 19 5A 17 58 94 6F
16 05 00 0A 13 09 06 11 07 19 5A 18 58 94 D2 13
0A
```

**Replacement** · Copy this block.

```text
16 13 07 11 07 18 5A 13 0C 16 0B 02 7B 50 14 00
04 06 07 94 11 0C 58 6F 16 05 00 0A 13 08 02 7B
50 14 00 04 06 07 17 58 94 11 0C 58 6F 16 05 00
0A 13 09 06 07 18 58 94 D2 13 0A 07 19 58 0B 00
00
```

#### 3. Repeat the table until all 2,000 rack IDs are populated

Start `0x00089B78` · End `0x00089B8F` inclusive · 24 bytes

**Original** · Check these bytes in the editor.

```text
11 07 07 3F F0 FE FF FF 02 7B 4F 14 00 04 20 D0
07 00 00 6F 1F 2D 00 06
```

**Replacement** · Copy this block.

```text
07 06 8E 69 3F EC FE FF FF 11 07 20 D0 07 00 00
3F D8 FE FF FF 00 00 00
```

#### 4. Skip the code that disables trunk sockets outside A

Start `0x00089D12` · End `0x00089D15` inclusive · 4 bytes

**Original** · Check these bytes in the editor.

```text
11 0C 2C 19
```

**Replacement** · Copy this block.

```text
00 00 2B 16
```

#### 5. Assign trunk IDs 2,001 through 2,005

Start `0x00089D2A` · End `0x00089D39` inclusive · 16 bytes

**Original** · Check these bytes in the editor.

```text
38 C8 00 00 00 73 FA 2C 00 06 25 20 D1 07 00 00
```

**Replacement** · Copy this block.

```text
00 00 73 FA 2C 00 06 25 20 D1 07 00 00 11 0C 58
```

#### 6. Keep rack ports active outside A

Start `0x00089E59` · End `0x00089E59` inclusive · 1 byte

**Original** · Check these bytes in the editor.

```text
17
```

**Replacement** · Copy this block.

```text
16
```

### Save the edited DLL

Choose **Save as** in HexEd.it, or **Export** if your browser offers that option. Save to a separate output folder as `UntangleTheInternet.Runtime.dll`. Check that the browser hasn’t added a suffix such as `(1)`.

<a id="verify-output"></a>
## Verify the output from either method

```

The size must still be **3,371,520 bytes**. The patched SHA-256 must match this value.

```text
73cbbc3d3a7c3ab479ea0702851e2240890eaa1f509123b795c5806e4683613f
```

If the check fails, leave the installed DLL untouched. Start again from the clean backup. For Method A, check that you downloaded the raw patch. For Method B, check the paste mode and starting address for each edit.

## Install or restore

With the game closed, copy the verified DLL into `UntangleTheInternet_Data\Managed`, replacing the file of the same name. Check that you can pick up and connect cables for sectors B–E and continue beyond 301 connections. Sector trunks still follow the usual power requirements.

To undo the patch, close the game, restore the original DLL from your backup, and use your pre-patch saves.
