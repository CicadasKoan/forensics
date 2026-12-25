# File Forensics Reference — Reading Every File Type

A deep reference for identifying and reading files you run into during forensics/CTF work — modern and legacy, roughly 1995 → 2026. For each type: what it is, how to confirm it, and the commands to crack it open. Lab/authorized data only.

Companion to the **Forensics & Stego cheatsheet** (that one is the workflow; this is the format encyclopedia).

---

## Table of Contents
1. [Universal triage](#1-universal-triage)
2. [Magic bytes (file signatures)](#2-magic-bytes-file-signatures)
3. [Images](#3-images)
4. [Documents](#4-documents)
5. [Archives & compression](#5-archives--compression)
6. [Audio](#6-audio)
7. [Video & containers](#7-video--containers)
8. [Executables & bytecode](#8-executables--bytecode)
9. [Disk & filesystem images](#9-disk--filesystem-images)
10. [Memory dumps](#10-memory-dumps)
11. [Network captures](#11-network-captures)
12. [Databases & structured data](#12-databases--structured-data)
13. [Email](#13-email)
14. [Encodings & crypto containers](#14-encodings--crypto-containers)
15. [Mac & legacy Apple formats](#15-mac--legacy-apple-formats)
16. [Fonts](#16-fonts)
17. [Retro / oddball](#17-retro--oddball)
18. [Unknown-file workflow](#18-unknown-file-workflow)
19. [Toolbox install](#19-toolbox-install)

---

## 1. Universal triage

Run these on anything before you care what it is:

```bash
file unknown                 # best-guess type from magic bytes
trid unknown                 # ranked guesses when `file` is unsure
exiftool unknown             # metadata for 100s of formats (images, docs, media, more)
binwalk unknown              # embedded files / signatures inside
binwalk -e unknown           # ...extract them
strings -n 8 unknown         # ASCII strings; add -e l / -e b for UTF-16
xxd unknown | head -40       # raw bytes + the magic header
```

`file` and `exiftool` alone identify and partially read the large majority of formats below.

---

## 2. Magic bytes (file signatures)

The real identity is in the first bytes, not the extension. Check with `xxd unknown | head`.

| Bytes (hex) | ASCII | Format |
|---|---|---|
| `FF D8 FF` | | JPEG |
| `89 50 4E 47 0D 0A 1A 0A` | `.PNG` | PNG |
| `47 49 46 38 37/39 61` | `GIF87a/89a` | GIF |
| `42 4D` | `BM` | BMP |
| `49 49 2A 00` / `4D 4D 00 2A` | `II*` / `MM` | TIFF (LE/BE) |
| `52 49 46 46 … 57 45 42 50` | `RIFF…WEBP` | WebP |
| `00 00 00 … 66 74 79 70` | `…ftyp` | MP4/MOV/HEIC/AVIF (ISO-BMFF) |
| `25 50 44 46 2D` | `%PDF-` | PDF |
| `25 21 50 53` | `%!PS` | PostScript/EPS |
| `D0 CF 11 E0 A1 B1 1A E1` | | OLE/CFB (old Office .doc/.xls/.ppt, .msi, .msg) |
| `50 4B 03 04` | `PK..` | ZIP (also DOCX/XLSX/PPTX, JAR, APK, ODT, EPUB) |
| `52 61 72 21 1A 07` | `Rar!` | RAR |
| `37 7A BC AF 27 1C` | `7z..` | 7-Zip |
| `1F 8B` | | GZIP |
| `42 5A 68` | `BZh` | BZIP2 |
| `FD 37 7A 58 5A` | `.7zXZ` | XZ |
| `75 73 74 61 72` | `ustar` | TAR (at offset 257) |
| `7F 45 4C 46` | `.ELF` | ELF (Linux/Unix binary) |
| `4D 5A` | `MZ` | DOS/Windows PE (.exe/.dll) |
| `CF FA ED FE` / `FE ED FA CE` | | Mach-O (macOS, LE/BE) |
| `CA FE BA BE` | | Java `.class` (also Mach-O fat binary) |
| `25 50 4E 47`… see PNG | | — |
| `53 51 4C 69 74 65` | `SQLite` | SQLite 3 database |
| `4F 67 67 53` | `OggS` | Ogg (Vorbis/Opus/Theora) |
| `66 4C 61 43` | `fLaC` | FLAC |
| `52 49 46 46 … 41 56 49` | `RIFF…AVI` | AVI |
| `1A 45 DF A3` | | Matroska/WebM (EBML) |
| `49 44 33` | `ID3` | MP3 (with ID3 tag) |

Legacy signatures: `60 EA` ARJ · `1A 08`/`1A 09` ARC · `2D 6C 68` (`-lh`) LHA/LZH · `5A 4F 4F` `ZOO` · `4D 53 43 46` `MSCF` CAB · `MSWIM`/`xar!`/`CD001` (ISO at 0x8001).

---

## 3. Images

### Modern raster
| Format | Era | Read / inspect |
|---|---|---|
| **JPEG** (.jpg/.jpeg) | 1992→ | `exiftool`, `identify -verbose`, `jpeginfo -c`; stego: `steghide extract -sf`, `outguess -r`, `stegseek f.jpg rockyou.txt` |
| **PNG** | 1996→ | `exiftool`, `pngcheck -v f.png` (chunk-level; flags corruption/appended data), `zsteg f.png` (LSB stego), `identify -verbose` |
| **GIF** | 1987→ | `exiftool`, `identify -verbose f.gif`; split frames: `convert f.gif frame_%03d.png`; `gifsicle --info` |
| **BMP** | 1990→ | `exiftool`, `identify`; `zsteg` works on BMP too |
| **TIFF** | 1986→ | `exiftool`, `tiffinfo f.tif`, `identify -verbose` |
| **WebP** | 2010→ | `exiftool`, `webpinfo f.webp`, `dwebp f.webp -o out.png` |
| **HEIC/HEIF** | 2015→ | `exiftool`, `heif-convert f.heic out.jpg` (libheif), `magick f.heic out.png` |
| **AVIF** | 2019→ | `exiftool`, `avifdec f.avif out.png` |
| **ICO/CUR** | 1995→ | `file`, `icotool -x f.ico` (icoutils), `identify` |
| **JPEG 2000** (.jp2) | 2000→ | `exiftool`, `opj_dump`, `magick` |

### Vector / layered / editor formats
| Format | Era | Read |
|---|---|---|
| **SVG** | 2001→ | It's XML — `cat`/`xmllint --format`; look for `<script>`, data URIs, hidden `<text>`. Render: `rsvg-convert`/`inkscape` |
| **PSD** (Photoshop) | 1990→ | `exiftool`, `magick f.psd -layers` ; `psd-tools` (python) to dump layers — hidden layers hold data |
| **XCF** (GIMP) | 1995→ | `xcf2png`/`xcftools`, or open in GIMP; layers again |
| **AI/EPS** | 1987→ | PostScript under the hood — `strings`, `pdftops`, Ghostscript (`gs`) |

### Legacy / retro raster
| Format | Era | Read |
|---|---|---|
| **PCX** (ZSoft) | 1985→ | `magick f.pcx out.png`, `identify` |
| **TGA** (Targa) | 1984→ | `magick`, `identify` |
| **PPM/PGM/PBM (PNM)** | 1988→ | plain-ish; `magick`, `pnmtopng`; sometimes ASCII you can `head` |
| **XPM/XBM** | 1989→ | C-source-like text — `cat` them; `magick` converts |
| **DjVu** (.djvu) | 1998→ | `djvudump`, `ddjvu -format=pdf f.djvu out.pdf`, `djvutxt` |
| **FLIF/BPG** | 2015→ | niche; `exiftool`, dedicated decoders (`flif`, `bpgdec`) |

> Images are the #1 stego carrier. On any image: `exiftool` → `strings` → `binwalk` → (`zsteg` for PNG/BMP, `steghide`/`stegseek`/`outguess` for JPEG) → **stegsolve** or **aperisolve.com** for bit-plane viewing.

---

## 4. Documents

### PDF (your main doc target)
```bash
pdfinfo f.pdf                 # metadata, page count, producer, dates
exiftool f.pdf               # more metadata
pdfid.py f.pdf               # flags: /JavaScript, /OpenAction, /EmbeddedFile, /Launch
pdf-parser.py f.pdf          # dump/inspect objects
pdftotext f.pdf out.txt      # extract text (hidden text included)
pdfimages -all f.pdf img     # extract embedded images
pdfdetach -list f.pdf        # list embedded/attached files; -saveall to pull them
peepdf f.pdf                 # interactive malicious-PDF analysis
qpdf --qdf --object-streams=disable f.pdf out.pdf   # decompress for raw reading
mutool show f.pdf            # another object inspector
```
Hidden content in PDFs: embedded files (`pdfdetach`), JavaScript (`pdfid`), objects behind compressed streams (`qpdf`), text under images (`pdftotext`), or incremental-save remnants (`strings` / older revisions).

### PostScript / EPS
```bash
strings f.ps ; gs -dNOPAUSE -dBATCH -sDEVICE=pngalpha -sOutputFile=o.png f.ps
```

### Modern Office (OOXML — .docx/.xlsx/.pptx)
These are **ZIP files**. Treat them as archives:
```bash
unzip -l f.docx              # it's a zip — list the XML parts
unzip f.docx -d out/         # extract; read word/document.xml, media/, embeddings/
exiftool f.docx              # author, dates, software
olevba f.docm                # extract/analyse VBA macros (maldocs)
oleid f.docx                 # risk indicators
```
Comments, tracked changes, hidden sheets, and author metadata all live in the XML. `grep -r` the extracted folder for flags.

### Legacy Office (OLE/CFB — .doc/.xls/.ppt, pre-2007)
Compound binary (`D0 CF 11 E0`):
```bash
oledump.py f.doc             # list streams; -s <n> -d dumps one
olevba f.doc                 # macros
exiftool f.doc
antiword f.doc               # extract text from old .doc
catdoc f.doc ; xls2csv f.xls ; catppt f.ppt   # text extraction
strings -e l f.doc           # old Word stores text in UTF-16 → use -e l
```

### Other document formats
| Format | Era | Read |
|---|---|---|
| **RTF** | 1987→ | It's text markup — `cat`, `strings`; `rtfobj` (oletools) pulls embedded objects/maldoc payloads; `unrtf --text` |
| **ODF** (.odt/.ods/.odp) | 2005→ | ZIP like OOXML — `unzip -l`, read `content.xml`; `exiftool` |
| **WordPerfect** (.wpd) | 1980s–90s | `libwpd` tools: `wpd2text`, `wpd2html`; LibreOffice opens them |
| **Lotus 1-2-3** (.wk1/.wk3/.wks) | 1983→ | LibreOffice/Gnumeric (`ssconvert f.wk1 out.csv`); `strings` for text |
| **dBASE** (.dbf) | 1980s→ | `dbview f.dbf`, `in2csv f.dbf` (csvkit), `mdb-export`-style; or python `dbfread` |
| **MS Access** (.mdb/.accdb) | 1992→ | `mdb-tables` / `mdb-export` (mdbtools), or `mdb-sql` |
| **CHM** (help) | 1997→ | `7z x f.chm`, `extract_chmLib`, `archmage` |
| **EPUB / MOBI / AZW** | 2007→ | EPUB is ZIP (`unzip -l`); MOBI/AZW: `calibre`'s `ebook-convert`, `mobitool` |
| **LaTeX / DVI** | 1980s→ | `.tex` is text; DVI: `dvitype`, `dvipdf` |
| **XPS / OXPS** | 2006→ | ZIP container — `unzip -l`; `mutool convert` |

---

## 5. Archives & compression

### Modern
```bash
unzip -l f.zip ; 7z l f.7z ; tar tvf f.tar ; tar tzvf f.tgz
7z x f.ext -o out/           # 7-Zip opens ZIP/RAR/7z/CAB/ISO/GZ/XZ and more — the universal extractor
unrar x f.rar ; unzip f.zip -d out/
gunzip f.gz ; bunzip2 f.bz2 ; unxz f.xz ; zstd -d f.zst ; lz4 -d f.lz4
cpio -idv < f.cpio ; ar x f.a
```
Password-protected? `zip2john`/`rar2john`/`7z2john` → `john`, or `fcrackzip -u -D -p rockyou.txt f.zip`.

### Legacy compression (you *will* meet these in old CTFs)
| Format | Era | Extract |
|---|---|---|
| **ARJ** | 1991→ | `arj x f.arj`, or `7z` |
| **LHA / LZH** | 1988→ | `lha x f.lzh`, `lhasa`, `7z` |
| **ACE** | 1998→ | `unace x f.ace` (old; CVE-ridden — sandbox it) |
| **ZOO** | 1986→ | `zoo x f.zoo` |
| **ARC** | 1985→ | `arc x f.arc`, `nomarch` |
| **CAB** (Windows) | 1996→ | `cabextract f.cab`, `7z` |
| **SIT/SITX** (StuffIt) | 1987→ | `unar f.sit` (The Unarchiver — handles tons of old formats), `7z` |
| **ISO / UDF** | 1988→ | `7z x f.iso`, `bsdtar`, or `mount -o loop` |
| **DMG** (Mac) | 1999→ | `7z x f.dmg`, `dmg2img` then mount |

> **`unar`/`lsar`** (The Unarchiver CLI) is the single best tool for weird/old archives — try it when nothing else opens the file.

---

## 6. Audio

| Format | Era | Read / extract |
|---|---|---|
| **WAV** | 1991→ | `exiftool`, `mediainfo`; **spectrogram** in Audacity/Sonic Visualiser; `steghide` hides in WAV; LSB: `python` or dedicated tools |
| **MP3** | 1993→ | `exiftool` (ID3 tags), `mediainfo`; stego: `mp3stego` (hide/extract); check ID3 comments with `id3v2 -l` |
| **FLAC** | 2001→ | `metaflac --list f.flac`, `exiftool`; spectrogram |
| **OGG** (Vorbis/Opus) | 2000→ | `exiftool`, `ogginfo`, `mediainfo` |
| **M4A/AAC** | 1997→ | `exiftool`, `mediainfo` (ISO-BMFF container like MP4) |
| **AIFF** | 1988→ | `exiftool`, `mediainfo` |
| **AU/SND** (Sun) | 1992→ | `file`, `sox f.au out.wav`, `mediainfo` |
| **MIDI** (.mid) | 1983→ | not audio — it's note events; `strings`, `midicsv f.mid out.csv`, listen in a player; messages can hide text |
| **MOD/XM/S3M/IT** (tracker) | 1987→ | `file`, play in OpenMPT/`xmp`; sample names + patterns can hold data |
| **VOC** (Creative) | 1990s | `sox f.voc out.wav` |

> Audio-stego order: **look at the spectrogram first** (text/images drawn into sound), then check tags/metadata, then tool-specific (mp3stego/steghide), then listen for DTMF or Morse.

---

## 7. Video & containers

```bash
exiftool f.mp4 ; mediainfo f.mp4           # metadata, codecs, track list
ffprobe f.mp4                               # stream/format detail
ffmpeg -i f.mp4 -map 0 out/                 # demux tracks (video/audio/subtitle/data)
ffmpeg -i f.mp4 frame_%04d.png              # extract frames (hidden stills)
mkvextract tracks f.mkv 0:v.h264 1:a.aac    # pull tracks from Matroska
AtomicParsley f.mp4 -T                      # MP4/MOV atom tree
```

| Format | Era | Notes |
|---|---|---|
| **MP4/MOV** | 2001/1998 | atom/box structure; attachments live in `udta`/`meta` |
| **AVI** | 1992 | RIFF chunks; `ffprobe`, old but common |
| **MKV/WebM** | 2002/2010 | EBML; subtitle & attachment tracks (`mkvextract attachments`) |
| **WMV/ASF** | 1999 | `ffprobe`, `mediainfo` |
| **FLV** | 2003 | `ffprobe`; legacy Flash video |
| **MPEG/VOB** | 1993 | `ffprobe`; DVD `.vob` |
| **RealMedia** (.rm/.rmvb) | 1997 | `ffprobe`, `mplayer` |
| **OGV** | 2008 | Ogg/Theora |

Subtitle & attachment tracks are a classic hiding spot — always list every track.

---

## 8. Executables & bytecode

```bash
file f ; exiftool f
strings -n 6 f               # URLs, paths, keys, flags
nm f ; objdump -d f | less   # symbols / disassembly
readelf -a f                 # ELF headers, sections, symbols
rabin2 -I f ; r2 f           # radare2 info + interactive RE
ltrace ./f ; strace ./f      # library/syscall tracing (run in a sandbox!)
gdb ./f                      # debugger
```

| Format | Era | Specifics |
|---|---|---|
| **ELF** | 1999→ (Unix) | `readelf`, `objdump`, Ghidra, `checksec` for mitigations |
| **PE (.exe/.dll)** | 1993→ (Win) | `pefile`/`pescan`, `rabin2 -I`, PEStudio, Ghidra; `floss` for obfuscated strings |
| **Mach-O** | 2000→ (macOS) | `otool -hV`, `nm`, Ghidra |
| **.NET** | 2002→ | decompile with `ilspycmd`/dnSpy/ILSpy (near-source) |
| **Java .class/.jar** | 1995→ | JAR is ZIP (`unzip -l`); decompile with `jd-cli`, `procyon`, `cfr` |
| **Android APK/DEX** | 2008→ | `apktool d f.apk`, `jadx f.apk` (to Java), `dex2jar` |
| **DOS MZ / COM** | 1983→ | 16-bit; `ndisasm`, DOSBox to run, Ghidra |
| **Python .pyc** | 1995→ | `uncompyle6`/`decompyle3` (match the Python version), `pycdc` |
| **Shellcode (raw)** | — | `objdump -D -b binary -m i386:x86-64 f`, `scdbg`, `blobrunner` |

> Never execute an unknown binary on your main box — a VM/sandbox only. Static analysis (`strings`, disassembly) first.

---

## 9. Disk & filesystem images

```bash
file image.dd ; mmls image.dd            # partition layout (Sleuth Kit)
fdisk -l image.dd
fls -r -o <offset> image.dd              # list files incl. deleted
icat -o <offset> image.dd <inode> > out  # extract a file by inode
testdisk image.dd                        # recover partitions / undelete
photorec image.dd                        # carve deleted files by signature
binwalk -e image.dd ; foremost -i image.dd -o out/   # carving
mount -o loop,ro,offset=$((512*2048)) image.dd /mnt  # mount a partition read-only
```

| Format | Era | Open with |
|---|---|---|
| **raw / dd / img** | always | Sleuth Kit, mount, Autopsy |
| **EWF / E01** (EnCase) | 2002→ | `ewfmount`/`ewfinfo` (libewf) → then Sleuth Kit; Autopsy opens directly |
| **AFF** | 2005→ | `affinfo`, `affconvert` |
| **VMDK/VHD/VHDX/QCOW2** | 2003→ | `qemu-nbd`, `guestmount`, `7z`, `libvmdk` |
| **ISO/UDF** | 1988→ | `7z x`, mount loop |
| **FAT/exFAT** | 1996/2006 | Sleuth Kit, mount; FAT undelete common in CTFs |
| **NTFS** | 1993→ | Sleuth Kit, `ntfs-3g`, `analyzeMFT` for `$MFT` |
| **ext2/3/4** | 1993→ | mount, Sleuth Kit, `extundelete`, `debugfs` |
| **HFS+/APFS** (Mac) | 1998/2017 | `apfs-fuse`, Sleuth Kit (HFS+) |

---

## 10. Memory dumps

```bash
# Volatility 3 (auto-detects OS)
vol -f dump.raw windows.info
vol -f dump.raw windows.pslist / pstree / cmdline / filescan / netscan / hashdump
vol -f dump.raw windows.dumpfiles --virtaddr 0x...
# Linux/Mac need a matching symbol table (ISF/profile)

# Volatility 2 (legacy; MUST set profile)
vol.py -f dump.raw imageinfo
vol.py -f dump.raw --profile=Win7SP1x64 pslist / cmdscan / consoles
```

| Format | Notes |
|---|---|
| **raw / .mem / .vmem / .lime** | feed straight to Volatility |
| **Windows crash dump** (.dmp) | `volatility`, WinDbg; `windows.info` |
| **hiberfil.sys** | hibernation image — `hibr2bin`/`volatility` |
| **pagefile.sys** | not structured — `strings`, carve with `bulk_extractor`/photorec |

---

## 11. Network captures

```bash
capinfos f.pcap                           # summary
tshark -r f.pcap -Y 'http.request' -T fields -e http.host -e http.request.uri
tshark -r f.pcap --export-objects http,out/    # pull transferred files
tcpdump -r f.pcap -A | less                # payloads as ASCII
foremost -i f.pcap -o out/                 # carve files out of packet bytes
```
| Format | Notes |
|---|---|
| **PCAP** | classic; Wireshark/tshark/tcpdump |
| **PCAPNG** | newer default; same tools |
| **USB captures** | HID keystrokes reconstructable — map usage codes to keys |
| **NetFlow/IPFIX** | flow records, not full packets — `nfdump` |

In Wireshark: **Follow TCP Stream**, **Export Objects**, and `frame contains "flag"`.

---

## 12. Databases & structured data

| Format | Era | Read |
|---|---|---|
| **SQLite** (.db/.sqlite) | 2004→ | `sqlite3 f.db '.tables'` then `.dump` / `SELECT`; browse with DB Browser; deleted rows: `strings`/`sqlite_deleted` carvers |
| **MySQL/Postgres dump** (.sql) | — | it's text — `cat`/`grep`; import to read fully |
| **MS Access** (.mdb/.accdb) | 1992→ | `mdb-tables`, `mdb-export f.mdb Table > out.csv` |
| **dBASE** (.dbf) | 1980s→ | `dbview`, `in2csv` |
| **Windows Registry hives** | 1993→ | `reglookup`, `hivexsh`, `python-registry`, RegRipper; hives: `SYSTEM`,`SOFTWARE`,`SAM`,`NTUSER.DAT` |
| **plist** (Apple) | 2002→ | `plutil -p f.plist`, `plistutil`; binary plists auto-convert |
| **JSON / XML / YAML** | — | `jq . f.json`, `xmllint --format`, `yq`; look for base64 blobs |
| **CSV/TSV** | — | `column -s, -t`, `csvkit` (`csvlook`, `csvstat`) |
| **Protobuf / MessagePack** | 2008→ | `protoc --decode_raw < f`, `msgpack` libs |

---

## 13. Email

| Format | Era | Read |
|---|---|---|
| **EML** (.eml) | — | plain RFC822 text — `cat`; `ripmime`/`munpack` to extract attachments; decode base64 bodies |
| **MSG** (Outlook) | 1997→ | OLE compound — `msgconvert f.msg` (to EML), `oledump.py`, `extract_msg` (python) |
| **PST/OST** (Outlook store) | 1997→ | `readpst f.pst` (libpst) → splits to MBOX/EML; `pffexport` (libpff) |
| **MBOX** | 1975→ | concatenated emails — `formail`/`mutt`, or python `mailbox` |
| **Maildir** | 1995→ | one file per message in `cur/new/tmp` — just read them |

Attachments and headers (`Received:`, originating IP, timestamps) are the usual gold.

---

## 14. Encodings & crypto containers

```bash
base64 -d ; base32 -d ; basenc --base16 -d        # base64/32/hex
xxd -r -p            # hex text → bytes
uudecode f           # uuencoded (begins "begin 644 ...")
echo TEXT | tr 'A-Za-z' 'N-ZA-Mn-za-m'            # ROT13
```
| Thing | Identify / open |
|---|---|
| **base64/32/85/58** | charset tells you which; **CyberChef "Magic"** auto-detects layered encodings |
| **uuencode / yEnc / xxencode** | old Usenet encodings — `uudecode`, `ydecode` |
| **GPG/PGP** (.gpg/.asc) | `gpg --list-packets f.gpg`; decrypt with key/passphrase |
| **OpenSSL enc** (Salted__) | `openssl enc -d -<cipher> -k pass -in f`; header `Salted__` (`53 61 6C 74`) |
| **KeePass** (.kdbx) | `keepass2john f.kdbx` → `john`; then `kpcli` |
| **ZIP crypto** | `zip2john` → `john`; or `bkcrack` for known-plaintext |
| **JWT** | three base64 parts split by `.` — decode header/payload; `jwt_tool` |
| **XOR'd data** | **CyberChef XOR Brute Force**, or key-recovery via known plaintext |

---

## 15. Mac & legacy Apple formats

| Format | Era | Read |
|---|---|---|
| **BinHex** (.hqx) | 1980s–90s | starts `(This file must be converted…`; `unar`, `macutils` `hexbin` |
| **MacBinary** (.bin) | 1985→ | `unar`, `macunpack` |
| **AppleDouble / ._files** | 1994→ | resource-fork sidecars; `unar`, or read with `python` |
| **Resource forks** | classic Mac | `unar` preserves them; data sometimes only in the fork |
| **StuffIt** (.sit/.sitx) | 1987→ | `unar`/`lsar` |
| **plist (binary)** | 2002→ | `plutil -convert xml1 f.plist -o -` |

---

## 16. Fonts

| Format | Era | Read |
|---|---|---|
| **TTF/OTF** | 1991/1996 | `otfinfo -i`, `fc-query`, `ttx f.ttf` (fonttools → XML); glyphs can hide data |
| **WOFF/WOFF2** | 2009/2014 | `woff2_decompress`, then `ttx` |
| **Type1/PFB, BDF, PCF** | 1980s–90s | `fontforge -lang=ff -c 'Open($1)…'`; legacy bitmap/outline fonts |

---

## 17. Retro / oddball

| Thing | Read |
|---|---|
| **QR / barcodes** in an image | `zbarimg f.png` |
| **Floppy images** (.img/.ima/.st/.adf) | `mtools` (`mdir -i f.img`), mount, or `HxC` for odd ones |
| **Cartridge/console ROMs** | `file`, emulator; `strings` for text; headers (iNES `4E 45 53 1A`) |
| **Savegames / proprietary blobs** | `binwalk`, `strings`, `xxd`; diff two saves to find fields |
| **Git repo** | `git log --all`, `git show`, check `.git/` for deleted commits/creds |
| **Whitespace stego** | trailing spaces/tabs — `cat -A f`, `stegsnow -C f` |
| **Zero-width unicode** | reveal with a hex view or a zero-width decoder |
| **Intel HEX / S-record** | firmware text formats — `objcopy -I ihex -O binary f.hex f.bin` |
| **Core dumps** | `gdb binary core`, `strings` |

---

## 18. Unknown-file workflow

1. `file` and `trid` — get a guess.
2. `xxd | head` — read the **magic bytes** (the extension may be wrong/missing).
3. No/odd magic? It may be **encoded** (base64/hex), **XOR'd**, **compressed**, or have a **stripped header** — check `strings`, try CyberChef "Magic".
4. `binwalk` — is another file *inside* it? Extract.
5. Match the magic to the tables above → use that format's tool.
6. Still stuck? `exiftool` (reads 100s of formats), `unar` (opens almost any archive), and `bulk_extractor` (pulls emails/URLs/cards/keys from any blob) are the long-shot trio.

---

## 19. Toolbox install

Most of this is on Kali/REMnux already. To fill gaps on Debian/Ubuntu:

```bash
sudo apt install -y file trid exiftool binwalk foremost scalpel sleuthkit \
  poppler-utils qpdf mupdf-tools imagemagick libimage-exiftool-perl \
  p7zip-full unar arj lhasa cabextract unrar zoo nomarch \
  libreoffice antiword catdoc mdbtools \
  ffmpeg mediainfo sox flac vorbis-tools \
  tshark tcpdump zbar-tools sqlite3 \
  libpst-dev libpff-utils fontforge fonttools \
  radare2 ltrace strace gdb apktool jadx
pip install oletools pdfid pdf-parser-py volatility3 extract-msg dbfread
# plus: Ghidra (GitHub), CyberChef (gchq.github.io/CyberChef), stegsolve, aperisolve.com
```

*For authorized forensics/CTF work on data you're allowed to analyze.*
