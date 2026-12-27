# Test 2: recreating Liber Primus pages 17-74

**Result: MATCH, 58 of 58.** Every recreated page has the same SHA-256 hash as the released JPG.

This test recreated 58 Liber Primus pages (17-74 in the full numbering, 0-57 in the unsolved numbering), including the pages with art. Each recreated JPG was compared with the released one by SHA-256 hash. The same hash means every byte is the same.

```text
one Word file per page  ->  PDF saved by Word 2010  ->  JPG made by ImageMagick and Ghostscript on Ubuntu 12.04
```

Full steps, settings and photos: **[WALKTHROUGH.md](WALKTHROUGH.md)**

## Result

| | |
|---|---|
| Pages tested | 58 of 58 |
| Matched | 58 |
| Did not match | 0 |
| Date | 27 December 2026 |

The end of the check in Ubuntu, with the total:

![Hash check results in Ubuntu](artifacts/06-results.png)

## Original hashes

Released pages, from [`liber-primus__images--full`](https://github.com/cicada-solvers/iddqd/tree/master/liber-primus__images--full). The name on each line is `page/output file`.

```text
197e1e153958b9a2736b09c10eea7d8bb00e0632fd22a8d9606840becc79942e  17/2.jpg
f804fae06a68315eb6206158a2b34f55fe157c7d663fa961639fbe8dfc52a39f  18/2.jpg
74e955ebe248e6d7442e2d2cd3029951f258017987d5762f48e7897cf6611e34  19/2.jpg
1453ef27ea607c6ea378d6472c908e77c2881caba33c72d1893caddee8dc1117  20/2.jpg
72bea2bfcd4f1b8e2095f882811d0f294e329d4b1bfe68f8ed5ec726d0a1e9d6  21/2.jpg
bcef0a3b80532b25a013052ec4394ab47ab69ce675b5b3db59cbad044e7adabd  22/2.jpg
4c7dce370242c67a7b785828d75547c042717b221d9d565d7dd097834c7b25d7  23/2.jpg
91a726a7dd59c6caa4d736b9ce72ceba0a2fa827d6b69a2d4057562b9303636c  24/2.jpg
6b1026dfdfb447a5a76819883fe576254e8a47fdf1e97ecf1825166833bc6f00  25/2.jpg
b8b7ee73d51de45833b36d864cb1c9067432cb4efadcf6c319eaef94d52c929d  26/2.jpg
1716e282c1d5e8a9ff911c01621e9b195d4728c7fa55ac857176a473eaba3239  27/2.jpg
26f0cb307a23dcb2adf03a70fb9c6da89746258a90fd9be5383b2757ab4aad30  28/2.jpg
6961f3f8eedba5b802fee9b40ad91fa604cd4e4394f9ba72853141ad71b19b21  29/2.jpg
3481daeed3ab2bea6effbe36eec22f74955bce87ca4b4ae8674be1d3f84ea08d  30/2.jpg
861037ea304b4d3b347cce18d97f25146f6f318cb748e59e6140d9eeaef6abd4  31/2.jpg
5543cfce96493b86eece3195b3f5ea6e779ff41551676600b0c2479fc18c0ec5  32/2.jpg
39780578c48d318310c3bccb0bc30e96adcb5b2de6e4a965000c55465375861d  33/1.jpg
f123b66eefa1b4409750c5ea3879bfe64728c6aa1e1398cb8fbd0fa8b1cf1f50  34/2.jpg
90fa414c464e86435bdb22f051f9670e886e3dd1c0b6d8954be94b86188da94b  35/2.jpg
b57ec6b12cb9a505eec6a77c64ddf63bf30a1bfb44dd5cdca35d900feed1b651  36/1.jpg
1ceef52570621785a021febff39003538f810179e5767ef5279a59c0c05c9985  37/2.jpg
c453ad16212b335a065069e9f755791b909225ed250b579eab205655e7a80c10  38/2.jpg
e232eb4649f89125d0edeab7022cbe189185d46ccbf0823fd964b6e71e9bafe7  39/2.jpg
d31a23cb3a2e50b505e1c468ffbb0106f5353f469bb5958b87ab929fc88decee  40/2.jpg
62148ef272d17bcedf5df30f6cc9e52df127113c18c1cf57ea92c75feedfce80  41/2.jpg
a7d6e597debff4f7c5b3516e1b02ca2e4fa5b37d972f567264ed2ec845013cff  42/2.jpg
ed88f5fcdca3d1f846538caa8be979aa28cde969eb99c9464d60daa26c1f9af7  43/2.jpg
c92c972f41dd038e136d8589aa7b113e268c36f2860c279cce712cd037cb3a8e  44/2.jpg
318bb587f4dcab11b4db7ba3b8bb13b7913ca79bb409e1c987595503a22e0522  45/2.jpg
6f769f266865ddb30b0cb34e82c664a87ba409f674dc52ad3af7c85be443fb5c  46/2.jpg
701b66d1fe98f730dadc5d7d8e1bc3b9a8e20547c1ffb423011f436037dba8b0  47/1.jpg
0cb60ca12b1bf5f9fc03026314018a0d5ee73f813ac86ca4197629c60f2cb80a  48/2.jpg
c0f778187a8e9ddbfc667a65929ac567430a2e38278a2022377984ac084e5f72  49/2.jpg
13ff4c8d8ab934032a001b8c1fda16433aa44a38dd7272b3ff0dd7ac8300c62d  50/2.jpg
6f1b4c04b64ee54c689478bd3986bb6ab8a3b81f48780562094e9f248e4e87f8  51/2.jpg
d713dd913d9b835ac61f298e8c0855f5093599e348edaedef964710db8664afa  52/2.jpg
3b54a31a9e796e2c01b4e80d46e1092dee2e1142a7c61873e282078e2c776cb9  53/2.jpg
cee96d7e71b7de4d4e57237faacefad791229c153202e8224e4bedda45fb8f43  54/2.jpg
aec1898f599f57265d6422f3082a481db94a27f62230affbadee595d05077f8c  55/2.jpg
d1b7ea5a6ffb79709753e3565d1d46e05edbe3d82ca70c3ed6065d46b131bd00  56/2.jpg
3f5af995b39f94f268d4aa94825a10f2429f4a3affa1921a7f627e6d1bfcfb69  57/2.jpg
134052dd794a7d11185cc6d942de3f9839bd2b767e0845b0f059f711b269bee2  58/2.jpg
e523427112ec6259e97d1711f0420469d961324dedb7dc4eac67ecd9543729f6  59/2.jpg
dc4cf22565ccabb2b3d366eb8bd6b74520e3169133a7bd725373aad2f49ac415  60/2.jpg
463cf95229ccb6ae179cdd0fce2338df9f616da0db38813573a9fb1706846208  61/2.jpg
898b614af5473937a9abfcdc618160ba80ea44b07d4a479da4526be6e33f28d9  62/2.jpg
05538b8ebf9ed2a5716d94284a753dd26582a0227f139cc4a27dc3f07b15d301  63/2.jpg
08ed86be5561c09ce5c773d8001b290cc505436db89637d66ea0f5a15818d1c8  64/2.jpg
341da69e9d579528dd17b7659e23de210720429111dc76c512843eb1983100ea  65/2.jpg
aa3f89156756edf8b796a470a14a3db96516ad2fedf1ed98ccabc1a1cddc0335  66/2.jpg
bd6d4a3678fa37197bd43c58861273dc59604b5b68dfa20de1ec13f0704be776  67/2.jpg
2b9d60f62b2bc65d040f7ae1bc0960d5a44ca251d2730d049a618074a83e208b  68/2.jpg
d34a38f51759284f68fb916122ed6774c3b498dddb5537929355ac674453a0f3  69/2.jpg
4ec7293ba72bd52384787646d204c8a68fefaf2d22673c40d27f23812d424548  70/2.jpg
dbc2cfca46a150689e60ea83015dcd54ace81245711fefe114d6076b96412ec4  71/2.jpg
a80191592add93a86ed3868f9e4e6ba3944ec20c9ffccc7d3e221b461344beba  72/2.jpg
a4c1c9ae1246c3197fc1d7bd0155cbc97f60d4bba84a104d45f180feab1814dc  73/1.jpg
1dabc100ddbf1fc49715219636984eb6ad96a2bd8035e196c12e66db77a1077b  74/2.jpg
```

## Recreated hashes

All 58 recreated files passed `sha256sum -c` against the list above, so their hashes are the same as the ones shown.

The recreated pages are in [recreated-jpegs](recreated-jpegs), copied from the Ubuntu VM and named by page number: `17/2.jpg` is `recreated-jpegs/17.jpg`, `33/1.jpg` is `recreated-jpegs/33.jpg`. The copies were hashed again after the move and all 58 still match.

## What this shows

- 32-bit Word 2010 on Windows Server 2012 R2, followed by ImageMagick and Ghostscript on Ubuntu 12.04, can make these 58 files exactly.
- The PDF to JPG tools matter. The same PDFs were tried on 7 pages with Cygwin's January 2014 packages, and **0 of 7** matched. Details are in the [walkthrough](WALKTHROUGH.md#side-test-cygwin).

## What this does not show

- That Cicada used this exact setup. The method was worked out from the released pages, and another system with the same tool versions might match too.
- Which other versions work. Only one Windows version, one Word version and one Ubuntu version were tested.
- What the text means.

## Credit and AI use

The method, fonts and Word files come from [Drop](https://github.com/Dr0pflux/). The supplied files do not say where the art pictures came from.

A person (me) set up Windows and Word, ran the PDF step and ran the conversion and hash check in Ubuntu.
