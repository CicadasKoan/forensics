# Rebuilding 9 Liber Primus pages byte for byte

Walkthrough of an outside test in normal desktop Word 2010, 25 December 2026.

**Result: MATCH, 9 of 9.** Pages 33–37 and 45–48 (full numbering) came out with the same SHA-256 hashes as the released JPGs.

```text
typed runes in Word 2010  ->  PDF saved by Word  ->  JPGs made by ImageMagick on Ubuntu 12.04
```

The method, rune font and Word document come from **Healthy Realist [DCPH]** (`PIPELINE.txt`, third edition, 25 December 2026). This test followed that method on a separate computer. The third edition says a 9 of 9 match in normal desktop Word had not been seen yet.

## What this shows, and what it does not

**It shows:**
- Normal desktop Word 2010 plus Ubuntu 12.04 can produce these nine files exactly.
- The released JPGs were not used as input. The Word document has no page images in it, and the released pages were never copied into either VM.

**It does not show:**
- That Cicada used this exact setup. The font was traced from the released pages, and the rune widths, hidden spaces and paper size were chosen to fit them.
- Which Word version, Windows version or printer the author had.
- Anything about the other pages, or what the text means.


## What was used

| Part | Version |
|---|---|
| Host | Windows 11 PC, VirtualBox 7.2 |
| Windows VM | Windows Server 2012 R2 Datacenter trial, build 9600, network unplugged |
| Word | Word 2010, `14.0.4760.1000 (32-bit)`, no service pack |
| Printer | MS Publisher Imagesetter (comes with Windows), port `FILE:` |
| Paper form | `LP`, 15.23 x 22.84 cm, all margins 0 |
| Ubuntu VM | Ubuntu 12.04 LTS desktop, 64-bit |
| ImageMagick | `8:6.6.9.7-5ubuntu3` |
| Ghostscript | `9.05~dfsg-0ubuntu4` |
| libjpeg-turbo8 | `1.1.90+svn733-0ubuntu4` |
| liblcms2-2 | `2.2+git20110628-2ubuntu3` |

### SHA-256 of the inputs

| File | SHA-256 |
|---|---|
| `LPRunes.ttf` | `199c8964942914a90acaeb567256f1f01ed18c9d7208f2f3e719b570890aa11d` |
| `LPpages.docx` | `b3445a1cf768bd49db38b0d2462244a50bab00eba84861b89f0a8b8d25716705` |
| Ubuntu 12.04 ISO | `eca367bb12f7bf197cfb2ab4835ac073b9ed902a8c37c075c28dd6b9f0e4bb55` |
| Server 2012 R2 trial VHD, before first start | `72cd912172536360085047430514e15deee72031a9152f3885dd9658ace0eee3` |
| Word 2010 x86 ISO | `52c83c86bef65904563cadfce37c819236dc867d2d6a53b2547753e7438035e4` |

- The Ubuntu hash matches the one Ubuntu publishes.
- The VHD came from Microsoft's download server. No published hash was found to compare it with.
- The download source of the Word ISO was not recorded. Its installer files were checked and carry valid Microsoft signatures.
- **Windows and Word are not included here.** Use your own licensed copy of Word.

Downloads: [Ubuntu 12.04](https://old-releases.ubuntu.com/releases/12.04/ubuntu-12.04-desktop-amd64.iso) · [Windows Server 2012 R2 trial](https://download.microsoft.com/download/5/8/1/58147EF7-5E3C-4107-B7FE-F296B05F435F/9600.16415.amd64fre.winblue_refresh.130928-2229_server_serverdatacentereval_en-us.vhd)

## Step 1. Set up the Windows VM

1. In VirtualBox, make a new VM: Windows 2012 (64-bit), 4096 MB RAM, 2 CPUs, EFI off, ISO box empty.
2. For the disk, choose **Use an Existing Virtual Hard Disk File** and pick the VHD. Do not let VirtualBox make a new disk.
3. **Settings > Network:** untick **Cable Connected**.
4. **Settings > Shared Folders:** add a folder holding `LPRunes.ttf` and `LPpages.docx`.
5. Start it, finish the Windows setup and sign in. Send Ctrl-Alt-Del with **Input > Keyboard > Insert Ctrl-Alt-Del**.
6. Choose **Devices > Insert Guest Additions CD image**, run `VBoxWindowsAdditions` and restart.
7. Copy both files to the VM's desktop from `\\VBOXSVR\<shared folder name>`.
8. Install 32-bit Word 2010. In **File > Help**, check the version and that it says (32-bit).
9. Right-click `LPRunes` only, then **Install**. In Word, pick the font `LPR` and type `ABC`. You should see runes. Close without saving.

## Step 2. Set the paper and printer

**Do not skip this.** Word stretches the page very slightly based on the default printer, even when saving a PDF. The older "A4 Rotated" instructions are wrong.

**Paper**
1. Close Word.
2. Open **Control Panel > Devices and Printers**, click any printer, then **Print server properties**, then the **Forms** tab.
3. Tick **Create a new form**. Name `LP`, units Metric, width `15.23cm`, height `22.84cm`, all margins `0`.
4. Click **Save Form**. Select `LP` again and check that the numbers stayed the same.

**Printer**
1. **Add a printer > The printer that I want isn't listed >** local printer with manual settings.
2. Use an existing port: **FILE: (Print to File)**.
3. Manufacturer **Generic**, printer **MS Publisher Imagesetter**.
4. Do not share it or print a test page.
5. Set it as the default printer. It must have the green tick.

## Step 3. Make the PDF

1. Open `LPpages.docx`. It should have 13 pages. Do not change anything.
2. Choose **File > Save As > PDF**, **Standard**, and set these under **Options**:

| Option | Setting |
|---|---|
| Page range | All |
| Create bookmarks | Off |
| Document structure tags for accessibility | On |
| ISO 19005-1 compliant (PDF/A) | Off |
| Bitmap text when fonts may not be embedded | On |

3. Save, then close Word without saving the document.

The PDF from this test was 1,328,748 bytes, SHA-256 `c314aba1856e91185bcbbe3d7677b5f1beb9449e16ae1042e5b3e2de9742fd9a`. **Yours will have a different hash**, because a PDF stores the time it was made. Only the JPG hashes should match.

## Step 4. Set up the Ubuntu VM

1. Make a new VM from the ISO: Ubuntu (64-bit), 4096 MB RAM, 2 CPUs, 25 GB disk, EFI off. Leave the network unplugged during the install.
2. After installing, connect the network. Refuse all updates and never run `upgrade`. Newer packages can break the match.
3. In a terminal (note the **s** in `old-releases`):

```bash
echo "deb http://old-releases.ubuntu.com/ubuntu precise main universe" | sudo tee /etc/apt/sources.list
sudo apt-get update
sudo apt-get install imagemagick ghostscript
```

4. Check the versions against the table above:

```bash
convert -version
gs --version
dpkg -l imagemagick ghostscript libjpeg-turbo8 liblcms2-2 | cat
```

## Step 5. Move the PDF and convert it

Any way of moving the PDF works if its hash stays the same. This is what was used here. With the Ubuntu VM shut down, let it reach the host:

```powershell
VBoxManage modifyvm "VM NAME" --nat-localhostreachable1=on
```

On the host, share the folder that holds the PDF:

```powershell
py -m http.server 8000 --bind 127.0.0.1 --directory "FOLDER"
```

In Ubuntu, download it and check that the hash is the same as on the host:

```bash
mkdir test1
cd test1
wget http://10.0.2.2:8000/LPpages.pdf
sha256sum LPpages.pdf
```

Then convert it:

```bash
convert -density 400 LPpages.pdf %d.jpg
sha256sum *.jpg
```

You get `0.jpg` to `12.jpg`. Files 0, 1, 7 and 8 are filler.

## The hashes

| File | Page | SHA-256 |
|---|---|---|
| `2.jpg` | 33 | `39780578c48d318310c3bccb0bc30e96adcb5b2de6e4a965000c55465375861d` |
| `3.jpg` | 34 | `f123b66eefa1b4409750c5ea3879bfe64728c6aa1e1398cb8fbd0fa8b1cf1f50` |
| `4.jpg` | 35 | `90fa414c464e86435bdb22f051f9670e886e3dd1c0b6d8954be94b86188da94b` |
| `5.jpg` | 36 | `b57ec6b12cb9a505eec6a77c64ddf63bf30a1bfb44dd5cdca35d900feed1b651` |
| `6.jpg` | 37 | `1ceef52570621785a021febff39003538f810179e5767ef5279a59c0c05c9985` |
| `9.jpg` | 45 | `318bb587f4dcab11b4db7ba3b8bb13b7913ca79bb409e1c987595503a22e0522` |
| `10.jpg` | 46 | `6f769f266865ddb30b0cb34e82c664a87ba409f674dc52ad3af7c85be443fb5c` |
| `11.jpg` | 47 | `701b66d1fe98f730dadc5d7d8e1bc3b9a8e20547c1ffb423011f436037dba8b0` |
| `12.jpg` | 48 | `0cb60ca12b1bf5f9fc03026314018a0d5ee73f813ac86ca4197629c60f2cb80a` |

These were compared with four local copies of the released pages: two `iddqd` copies, the `scream314` archive and the `micheloosterhof` archive. All four matched 9 of 9. They may share an original source.

Check it yourself against [`liber-primus__images--full`](https://github.com/cicada-solvers/iddqd/tree/master/liber-primus__images--full). In the "unsolved" numbering, page N is full page N + 17.

## Problems we hit

| Problem | Fix |
|---|---|
| "No bootable medium found" on Windows | VirtualBox had made a new empty disk. Attach the downloaded VHD instead. |
| Copy of the Windows VHD had the wrong hash | The copy was bad, probably interrupted. Copy it again and re-check. |
| Ubuntu froze at "going down for reboot" | The install was finished. Power the VM off and start it again. |
| Windows still showed the old CD | Restart the VM. |
| "Does not appear to be a valid font" | `LPpages.docx` was selected along with the font. Select only `LPRunes`. |
| `apt-get` could not find the server | The address was typed as `old-release`. It needs an **s**. |
| `convert: missing an image filename` | `%d.jpg` was left off the end of the command. |

## Still to do

- **Control test:** change only the default printer back to Microsoft XPS Document Writer and make the PDF again. `PIPELINE.txt` says Letter paper gives 0 of 9, with `2.jpg` starting `33de5b55`. This was not run here.
- **Repeats by other people**, ideally with no AI help.
