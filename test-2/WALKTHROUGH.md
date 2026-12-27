# Test 2 walkthrough: pages 17-74

Short summary and hashes: [README.md](README.md)

## What was used

The same two virtual machines as test 1.

| Part | Version |
|---|---|
| Windows VM | Windows Server 2012 R2 Datacenter trial, build 9600, network unplugged |
| Word | Word 2010, `14.0.4760.1000 (32-bit)` |
| Printer | MS Publisher Imagesetter, port `FILE:` |
| Paper form | `LP`, 15.23 x **22.82** cm, all margins 0 |
| Ubuntu VM | Ubuntu 12.04 LTS desktop, 64-bit |
| ImageMagick | `8:6.6.9.7-5ubuntu3` |
| Ghostscript | `9.05~dfsg-0ubuntu4` |

| Input | SHA-256 |
|---|---|
| `Liber_Primus_recreated.zip` | `698c21c55749358a76598091cd23d79779f1102a50c82845f018d965e242bb04` |
| `LPRunes.ttc` | `5890f2292dd3b583390b88237bea4706c7ea12da559c099ce6a264bd83688a53` |
| `LPFutura.ttf` | `d9d757f4385999c15a4208c9e8ed9f1b3053c8834d222fdc6a3fe85e7e854b86` |

### Changes from test 1

- The paper is 22.82 cm high, not 22.84 cm.
- There are two new fonts.
- Each page has its own Word file.
- Pages with art are included.


## Step 1. Set up Windows

1. Copy `docx`, `fonts`, `README.txt` and `HASHES.txt` from the zip into the shared folder. Leave out `pdf`.
2. Take a snapshot of both VMs.
3. Install `LPRunes.ttc` and `LPFutura.ttf`.
4. Open **Devices and Printers**, click a printer, then **Print server properties > Forms**.
5. Delete the old `LP` form from test 1.
6. Tick **Create a new form**. Name `LP`, units Metric, width `15.23cm`, height `22.82cm`, all margins `0`. Click **Save Form**.
7. Check that MS Publisher Imagesetter is still the default printer, with the green tick.
8. Restart Windows.

The `LP` form with its size showing, and MS Publisher Imagesetter as the default printer:

![LP paper form, 15.23 x 22.82 cm, and default printer](artifacts/01-lp-paper-form.png)

## Step 2. Make the PDFs

1. Open `LP_page_45.docx`. Go to **Page Layout > Size > More Paper Sizes** and open the **Paper size** list. `LP` must be in it. Do not pick it. Click **Cancel** and close Word.
2. Make an empty folder called `my-pdf` in the shared folder.
3. Open a blank document in Word and press **Alt+F11**.
4. Choose **Insert > Module**, paste in the text of [make-pdfs.txt](make-pdfs.txt), and press **F5**.

The macro opens each Word file, exports it as a PDF from Word, and closes it without saving. It uses these settings:

| Option | Setting |
|---|---|
| Optimize for | Standard |
| Page range | All |
| Create bookmarks | Off |
| Document structure tags | On |
| PDF/A | Off |
| Bitmap text when fonts may not be embedded | On |

The same PDFs can be made by hand with **File > Save As > PDF**.

The PDF options in Word:

![PDF options](artifacts/05-pdf-options.png)

All 58 PDFs made, with the printer name:

![58 of 58 PDFs made](artifacts/07-pdfs-made.png)

## Step 3. Move the PDFs and convert them

Put a copy of `HASHES.txt` in `my-pdf`. On the host, share the folder that contains `my-pdf`:

```powershell
py -m http.server 8000 --bind 127.0.0.1 --directory "FOLDER"
```

In Ubuntu, download everything into a new folder:

```bash
mkdir ~/test-2
cd ~/test-2
wget -r -np -nd -A pdf,txt,sh http://10.0.2.2:8000/my-pdf/
```

Convert all 58. Each page gets its own folder so the files do not overwrite each other:

```bash
for p in $(seq 17 74); do mkdir -p $p; convert -density 400 LP_page_$p.pdf $p/%d.jpg; done
```

The page is the last JPG in each folder, `1.jpg` or `2.jpg`. The others are filler.

## Step 4. Compare the hashes

Make a list of the original hashes, check every page against it, and count the matches:

```bash
tr -d '\r' < HASHES.txt | awk '$3 ~ /jpg$/ {print $4 " *" $1 "/" $3}' > original.txt
sha256sum -c original.txt | tee results.txt
grep -c OK results.txt
```

The end of the list, with the total:

![Hash check results](artifacts/06-results.png)

**Result: 58 of 58 OK.**

## Side test: Cygwin

Cygwin runs Linux-style tools on Windows. This test asked whether the PDF to JPG step could have been done on the same Windows PC, with no Ubuntu.

- Cygwin packages came from the [Cygwin Time Machine](http://www.crouchingtigerhiddenfruitbat.org/Cygwin/timemachine.html) archive, dated 4 January 2014.
- They were installed in the Windows VM and used on 7 of the same PDFs: pages 45, 33, 17, 25, 39, 60 and 73.
- The command was the same: `convert -density 400`. The script is [cygtest.sh](cygtest.sh).

| Tool | Ubuntu 12.04 | Cygwin, January 2014 |
|---|---|---|
| ImageMagick | 6.6.9.7 | 6.7.6.3 |
| Ghostscript | 9.05 | 9.10, then 9.06 |
| JPG library | libjpeg-turbo 1.1.90 | libjpeg 8b |

**Result: 0 of 7 with Ghostscript 9.10, and 0 of 7 with Ghostscript 9.06.**

| Page | Cygwin hash starts (Ghostscript 9.06) | Original starts |
|---|---|---|
| 45 | `af99c2d63330ecca` | `318bb587f4dcab11` |
| 33 | `4c4407aa6369a498` | `39780578c48d3183` |
| 17 | `54394e76f8f64941` | `197e1e153958b9a2` |
| 25 | `cd10950a49ecc36d` | `6b1026dfdfb447a5` |
| 39 | `c909e853049502c0` | `e232eb4649f89125` |
| 60 | `ad9ad49e9d6d8481` | `dc4cf22565ccabb2` |
| 73 | `03037afea6d0a186` | `a4c1c9ae1246c319` |

![Cygwin results](artifacts/08-cygwin-results.png)

Notes:

- Page 73 gave the same wrong hash with both Ghostscript versions, so changing Ghostscript made no difference there. The cause of the mismatch was not found.
- Ghostscript 9.05 was not in any of the five Cygwin package lists checked, from May 2012 to January 2014.
- This only rules out the Cygwin setups tested here, not every Cygwin setup.
