# Recreating 9 Liber Primus pages, byte for byte

**This test shows that Liber Primus pages can be recreated from typed runes, and that the results can be checked against the original files by hash.**

Nine pages (33–37 and 45–48, full numbering) were made again from a Word document. All nine came out with the same SHA-256 hash as the released JPG, so every byte is the same.

```text
typed runes in Word 2010  ->  PDF saved by Word  ->  JPGs made by ImageMagick on Ubuntu 12.04
```

Full steps, settings and photos: **[WALKTHROUGH.md](WALKTHROUGH.md)**

## Original and recreated hashes

- **Original:** the released page, from [`liber-primus__images--full`](https://github.com/cicada-solvers/iddqd/tree/master/liber-primus__images--full) in the `iddqd` archive.
- **Recreated:** the JPG made in this test on 25 December 2026.

```text
Page 33   MATCH
  original   39780578c48d318310c3bccb0bc30e96adcb5b2de6e4a965000c55465375861d
  recreated  39780578c48d318310c3bccb0bc30e96adcb5b2de6e4a965000c55465375861d   (2.jpg)

Page 34   MATCH
  original   f123b66eefa1b4409750c5ea3879bfe64728c6aa1e1398cb8fbd0fa8b1cf1f50
  recreated  f123b66eefa1b4409750c5ea3879bfe64728c6aa1e1398cb8fbd0fa8b1cf1f50   (3.jpg)

Page 35   MATCH
  original   90fa414c464e86435bdb22f051f9670e886e3dd1c0b6d8954be94b86188da94b
  recreated  90fa414c464e86435bdb22f051f9670e886e3dd1c0b6d8954be94b86188da94b   (4.jpg)

Page 36   MATCH
  original   b57ec6b12cb9a505eec6a77c64ddf63bf30a1bfb44dd5cdca35d900feed1b651
  recreated  b57ec6b12cb9a505eec6a77c64ddf63bf30a1bfb44dd5cdca35d900feed1b651   (5.jpg)

Page 37   MATCH
  original   1ceef52570621785a021febff39003538f810179e5767ef5279a59c0c05c9985
  recreated  1ceef52570621785a021febff39003538f810179e5767ef5279a59c0c05c9985   (6.jpg)

Page 45   MATCH
  original   318bb587f4dcab11b4db7ba3b8bb13b7913ca79bb409e1c987595503a22e0522
  recreated  318bb587f4dcab11b4db7ba3b8bb13b7913ca79bb409e1c987595503a22e0522   (9.jpg)

Page 46   MATCH
  original   6f769f266865ddb30b0cb34e82c664a87ba409f674dc52ad3af7c85be443fb5c
  recreated  6f769f266865ddb30b0cb34e82c664a87ba409f674dc52ad3af7c85be443fb5c   (10.jpg)

Page 47   MATCH
  original   701b66d1fe98f730dadc5d7d8e1bc3b9a8e20547c1ffb423011f436037dba8b0
  recreated  701b66d1fe98f730dadc5d7d8e1bc3b9a8e20547c1ffb423011f436037dba8b0   (11.jpg)

Page 48   MATCH
  original   0cb60ca12b1bf5f9fc03026314018a0d5ee73f813ac86ca4197629c60f2cb80a
  recreated  0cb60ca12b1bf5f9fc03026314018a0d5ee73f813ac86ca4197629c60f2cb80a   (12.jpg)
```

The recreated hashes on the Ubuntu screen:

![SHA-256 hashes of the recreated JPGs in Ubuntu](artifacts/hash.png)

`0`, `1`, `7` and `8.jpg` are filler pages, so they have no original to compare with.

## What this does not prove

- That Cicada used this exact setup. The font was traced from the released pages, and the spacing and paper size were chosen to fit them.
- Anything about the other pages, or what the text means.

## Credit and AI use

The method, rune font and Word document come from **[Drop](https://github.com/Dr0pflux/)**, who worked them out with an AI (Claude). In this test a person ran Word, made the PDF and ran the conversion.
