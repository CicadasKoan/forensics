# Cicada disc compared with Core-4.7.2.iso

Stock image SHA-256: `d5eca64a8b49dc0bae1f9c97c921ef90cdf62365274d6699d2a0ba2c0980baba`

## 1. The discs, file by file

| Cicada disc | Stock disc | Result | Sizes | Dates (UTC) |
|---|---|---|---|---|
| /AUDIO/761.MP3 |  | only on the Cicada disc | 4010732 /  | 2013-01-04 03:29:26 /   |
| /BOOT/3301.IMG | /boot/core.gz | renamed from /boot/core.gz; repacked boot image (see the boot-image comparison) | 5494774 / 5384971 | 2013-01-04 04:18:37 / 2012-12-22 16:26:22  |
| /BOOT/ISOLINUX/BOOT.CAT | /boot/isolinux/boot.cat | boot catalogue; fields that differ: image_sector | 2048 / 2048 | 2013-01-04 04:19:55 / 2012-12-22 16:26:22  |
| /BOOT/ISOLINUX/ISOLINUX.BIN | /boot/isolinux/isolinux.bin | identical apart from the 56-byte boot info table (bytes 8-63) that mkisofs writes | 14336 / 14336 | 2013-01-04 04:18:40 / 2012-12-22 16:19:15  |
| /BOOT/ISOLINUX/ISOLINUX.CFG | /boot/isolinux/isolinux.cfg | text changed (diffs/iso_isolinux_cfg.diff) | 214 / 249 | 2012-12-24 06:31:49 / 2012-08-25 19:27:34  |
| /BOOT/ISOLINUX/ISOLINUX.TXT | /boot/isolinux/boot.msg | renamed from /boot/isolinux/boot.msg; text changed (diffs/iso_isolinux_txt.diff) | 12 / 221 | 2012-12-24 06:31:49 / 2011-06-04 17:40:47  |
| /BOOT/ISOLINUX/SPLASH.RLE |  | only on the Cicada disc | 14120 /  | 2013-01-02 23:13:18 /   |
| /BOOT/VMLINUZ | /boot/vmlinuz | identical bytes | 2491968 / 2491968 | 2012-12-24 06:31:49 / 2012-02-21 19:13:29  |
| /DATA/560.13 |  | only on the Cicada disc | 118818811 /  | 2013-01-04 04:14:57 /   |
| /DATA/560.17 |  | only on the Cicada disc | 1183811 /  | 2013-01-03 01:22:10 /   |
| /DATA/_560.00 |  | only on the Cicada disc | 3992970 /  | 2013-01-04 04:19:32 /   |
|  | /boot/isolinux/f2 | only on the stock disc |  / 870 |  / 2012-04-11 14:27:35  |
|  | /boot/isolinux/f3 | only on the stock disc |  / 1059 |  / 2012-04-11 14:19:39  |
|  | /boot/isolinux/f4 | only on the stock disc |  / 929 |  / 2011-08-16 06:19:17  |

Diff or detail for `/BOOT/ISOLINUX/BOOT.CAT`:

```
Cicada {'platform': 0, 'id': '', 'bootable': True, 'media': 0, 'load_segment': 0, 'system_type': 0, 'sectors': 4, 'image_sector': 30, 'rest_zero': True} / stock {'platform': 0, 'id': '', 'bootable': True, 'media': 0, 'load_segment': 0, 'system_type': 0, 'sectors': 4, 'image_sector': 37, 'rest_zero': True}
```

Diff or detail for `/BOOT/ISOLINUX/ISOLINUX.CFG`:

```diff
--- stock/boot/isolinux/isolinux.cfg
+++ cicada/BOOT/ISOLINUX/ISOLINUX.CFG
@@ -1,16 +1,12 @@
-display boot.msg
-default microcore
-label microcore
+display isolinux.txt
+default 3301
+label 3301
 	kernel /boot/vmlinuz
-	append initrd=/boot/core.gz loglevel=3
+	append initrd=/boot/3301.img loglevel=3
 
 label mc
 	kernel /boot/vmlinuz
-	append initrd=/boot/core.gz loglevel=3
+	append initrd=/boot/3301.img loglevel=3
 implicit 0	
 prompt 1	
-timeout 300
-F1 boot.msg
-F2 f2
-F3 f3
-F4 f4
+timeout 10
```

Diff or detail for `/BOOT/ISOLINUX/ISOLINUX.TXT`:

```diff
--- stock/boot/isolinux/boot.msg
+++ cicada/BOOT/ISOLINUX/ISOLINUX.TXT
@@ -1,7 +1 @@
-<^L>
-  _
- ( -  Micro Core is distributed with ABSOLUTELY NO WARRANTY.
- //\         A Busybox & Fltk minimal desktop.
- v_/_          http://www.tinycorelinux.com
-
-Press <Enter> to begin or F2, F3, or F4 to view boot options.
+<^X>splash.rle
```

## 2. Volume fields

| Field | Cicada | Stock |
|---|---|---|
| system identifier | 'LINUX' | 'LINUX' |
| volume identifier | 'CDROM' | 'Core' |
| volume set identifier | '' | '' |
| publisher identifier | '' | '' |
| preparer identifier | '' | '' |
| application identifier | 'MKISOFS ISO 9660/HFS FILESYSTEM BUILDER & CDRECORD CD-R/DVD CREATOR (C) 1993 E.YOUNGDALE (C) 1997 J.PEARSON/J.SCHILLING' | 'MKISOFS ISO 9660/HFS FILESYSTEM BUILDER & CDRECORD CD-R/DVD CREATOR (C) 1993 E.YOUNGDALE (C) 1997 J.PEARSON/J.SCHILLING' |
| volume created | 2013-01-03 23:19:55 local, UTC-5:00 = 2013-01-04 04:19:55 UTC | 2012-12-22 08:26:22 local, UTC-8:00 = 2012-12-22 16:26:22 UTC |
| volume modified | 2013-01-03 23:19:55 local, UTC-5:00 = 2013-01-04 04:19:55 UTC | 2012-12-22 08:26:22 local, UTC-8:00 = 2012-12-22 16:26:22 UTC |
| Rock Ridge / Joliet | False / False | True / True |
| mastering record | MKI Thu Jan  3 23:19:55 2013 3.00 -o output.iso -b boot/isolinux/isolinux.bin -c boot/isolinux/boot.cat -no-emul-boot -boot-load-size 4 -boot-info-table NewCDR/ | MKI Sat Dec 22 08:26:22 2012 2.01.01a42 -pad -l -r -J -V Core -no-emul-boot -boot-load-size 4 -boot-info-table -b boot/isolinux/isolinux.bin -c boot/isolinux/boot.cat -hide-rr-moved -o iso/Core-4.7.2.iso master |
| boot catalogue | {'platform': 0, 'id': '', 'bootable': True, 'media': 0, 'load_segment': 0, 'system_type': 0, 'sectors': 4, 'image_sector': 30, 'rest_zero': True} | {'platform': 0, 'id': '', 'bootable': True, 'media': 0, 'load_segment': 0, 'system_type': 0, 'sectors': 4, 'image_sector': 37, 'rest_zero': True} |

## 3. The boot images (3301.img against /boot/core.gz)

| | Count |
|---|---|
| entries in the Cicada image | 1201 |
| entries in the stock image | 1195 |
| identical (content, permissions, owner) | 1192 |
| same content, different permissions or owner | 1 |
| changed content | 2 |
| added by Cicada | 6 |
| removed by Cicada | 0 |

Release file: Cicada '4.7.2', stock '4.7.2'.

### Added by Cicada (6)

* `usr/local/bin/cicada`: Cicada file 755 0:0 106 bytes, sha256 e5231e14d404c43a
* `usr/local/bin/message.txt`: Cicada file 644 0:0 65 bytes, sha256 c4ba455cd05d9874
* `usr/local/bin/prime_echo`: Cicada file 755 0:0 12248 bytes, sha256 1ab3a8f4520a3d93
* `usr/local/bin/message.txt.asc`: Cicada file 644 0:0 948 bytes, sha256 4401b6536f99d971
* `tmp/folly`: Cicada file 644 0:0 3368 bytes, sha256 7e5ec097728197f5
* `tmp/wisdom`: Cicada file 644 0:0 3368 bytes, sha256 7e5ec097728197f5

### Removed by Cicada (0)


### Changed by Cicada (2)

* `etc/init.d/tc-config`: Cicada file 775 0:50 16062 bytes, sha256 4ecb6f2c2c4764f7; stock file 775 0:50 16060 bytes, sha256 1f7b4c712ba3dce4
* `etc/passwd`: Cicada file 664 0:50 175 bytes, sha256 5c6b7a818b18310e; stock file 664 0:50 161 bytes, sha256 04a4e9cb92a71d41

### Same content, different permissions or owner (1)

* `.`: Cicada dir 755 0:0 0 bytes; stock dir 775 0:50 0 bytes

### Diff of `etc/init.d/tc-config` (stock to Cicada)

```diff
--- stock/etc/init.d/tc-config
+++ cicada/etc/init.d/tc-config
@@ -246,9 +246,9 @@
 fi
 echo "$USER" > /etc/sysconfig/tcuser
 mkdir -p /home/"$USER"
-if [ -n "$SUPERUSER" ]; then
+#if [ -n "$SUPERUSER" ]; then
 	touch /etc/sysconfig/superuser
-fi
+#fi
 
 # Setup base directories for TCE Applicatons 
 [ -d "$TCEINSTALLED" ] || mkdir "$TCEINSTALLED"
```

### Diff of `etc/passwd` (stock to Cicada)

```diff
--- stock/etc/passwd
+++ cicada/etc/passwd
@@ -1,4 +1,4 @@
-root:x:0:0:root:/root:/bin/sh
+root:x:0:0:root:/root:/usr/local/bin/cicada
 lp:x:7:7:lp:/var/spool/lpd:/bin/sh
 nobody:x:65534:65534:nobody:/nonexistent:/bin/false
 tc:x:1001:50:Linux User,,,:/home/tc:/bin/sh
```

### Added file `usr/local/bin/cicada` (106 bytes)

```
#!/bin/ash

clear
/usr/local/bin/prime_echo
clear

cat /usr/local/bin/message.txt

sleep 10

/sbin/reboot

```

### Added file `usr/local/bin/message.txt` (65 bytes)

```


@1231507051321

The key is all around you.

Good luck.

3301



```

### Added file `usr/local/bin/prime_echo` (12248 bytes)

```
#!/bin/ash 

echo -n "2	"; sleep .05
echo -n "3	"; sleep .05
echo -n "5	"; sleep .05
echo -n "7	"; sleep .05
echo -n "11	"; sleep .05
echo -n "13	"; sleep .05
echo -n "17	"; sleep .05
echo -n "19	"; sleep .05
echo -n "23	"; sleep .05
echo  "29	"; sleep .05
echo -n "31	"; sleep .05
echo -n "37	"; sleep .05
echo -n "41	"; sleep .05
echo -n "43	"; sleep .05
echo -n "47	"; sleep .05
echo -n "53	"; sleep .05
echo -n "59	"; sleep .05
echo -n "61	"; sleep .05
echo -n "67	"; sleep .05
echo  "71	"; sleep .05
echo -n "73	"; sleep .05
echo -n "79	"; sleep .05
echo -n "83	"; sleep .05
echo -n "89	"; sleep .05
echo -n "97	"; sleep .05
echo -n "101	"; sleep .05
echo -n "103	"; sleep .05
echo -n "107	"; sleep .05
echo -n "109	"; sleep .05
echo  "113	"; sleep .05
echo -n "127	"; sleep .05
echo -n "131	"; sleep .05
echo -n "137	"; sleep .05
echo -n "139	"; sleep .05
echo -n "149	"; sleep .05
echo -n "151	"; sleep .05
echo -n "157	"; sleep .05
echo -n "163	"; sleep .05
echo -n "167	"; sleep .05
echo  "173	"; sleep .05
echo -n "179	"; sleep .05
echo -n "181	"; sleep .05
echo -n "191	"; sleep .05
echo -n "193	"; sleep .05
echo -n "197	"; sleep .05
echo -n "199	"; sleep .05
echo -n "211	"; sleep .05
echo -n "223	"; sleep .05
echo -n "227	"; sleep .05
echo  "229	"; sleep .05
echo -n "233	"; sleep .05
echo -n "239	"; sleep .05
echo -n "241	"; sleep .05
echo -n "251	"; sleep .05
echo -n "257	"; sleep .05
echo -n "263	"; sleep .05
echo -n "269	"; sleep .05
echo -n "271	"; sleep .05
echo -n "277	"; sleep .05
echo  "281	"; sleep .05
echo -n "283	"; sleep .05
echo -n "293	"; sleep .05
echo -n "307	"; sleep .05
echo -n "311	"; sleep .05
echo -n "313	"; sleep .05
echo -n "317	"; sleep .05
echo -n "331	"; sleep .05
echo -n "337	"; sleep .05
echo -n "347	"; sleep .05
echo  "349	"; sleep .05
echo -n "353	"; sleep .05
echo -n "359	"; sleep .05
echo -n "367	"; sleep .05
echo -n "373	"; sleep .05
echo -n "379	"; sleep .05
echo -n "383	"; sleep .05
echo -n "389	"; sleep .05
echo -n "397	"; sleep .05
echo -n "401	"; sleep .05
echo  "409	"; sleep .05
echo -n "419	"; sleep .05
echo -n "421	"; sleep .05
echo -n "431	"; sleep .05
echo -n "433	"; sleep .05
echo -n "439	"; sleep .05
echo -n "443	"; sleep .05
echo -n "449	"; sleep .05
echo -n "457	"; sleep .05
echo -n "461	"; sleep .05
echo  "463	"; sleep .05
echo -n "467	"; sleep .05
echo -n "479	"; sleep .05
echo -n "487	"; sleep .05
echo -n "491	"; sleep .05
echo -n "499	"; sleep .05
echo -n "503	"; sleep .05
echo -n "509	"; sleep .05
echo -n "521	"; sleep .05
echo -n "523	"; sleep .05
echo  "541	"; sleep .05
echo -n "547	"; sleep .05
echo -n "557	"; sleep .05
echo -n "563	"; sleep .05
echo -n "569	"; sleep .05
echo -n "571	"; sleep .05
echo -n "577	"; sleep .05
echo -n "587	"; sleep .05
echo -n "593	"; sleep .05
echo -n "599	"; sleep .05
echo  "601	"; sleep .05
echo -n "607	"; sleep .05
echo -n "613	"; sleep .05
echo -n "617	"; sleep .05
echo -n "619	"; sleep .05
echo -n "631	"; sleep .05
echo -n "641	"; sleep .05
echo -n "643	"; sleep .05
echo -n "647	"; sleep .05
echo -n "653	"; sleep .05
echo  "659	"; sleep .05
echo -n "661	"; sleep .05
echo -n "673	"; sleep .05
echo -n "677	"; sleep .05
echo -n "683	"; sleep .05
echo -n "691	"; sleep .05
echo -n "701	"; sleep .05
echo -n "709	"; sleep .05
echo -n "719	"; sleep .05
echo -n "727	"; sleep .05
echo  "733	"; sleep .05
echo -n "739	"; sleep .05
echo -n "743	"; sleep .05
echo -n "751	"; sleep .05
echo -n "757	"; sleep .05
echo -n "761	"; sleep .05
echo -n "769	"; sleep .05
echo -n "773	"; sleep .05
echo -n "787	"; sleep .05
echo -n "797	"; sleep .05
echo  "809	"; sleep .05
echo -n "811	"; sleep .05
echo -n "821	"; sleep .05
echo -n "823	"; sleep .05
echo -n "827	"; sleep .05
echo -n "829	"; sleep .05
echo -n "839	"; sleep .05
echo -n "853	"; sleep .05
echo -n "857	"; sleep .05
echo -n "859	"; sleep .05
echo  "863	"; sleep .05
echo -n "877	"; sleep .05
echo -n "881	"; sleep .05
echo -n "883	"; sleep .05
echo -n "887	"; sleep .05
echo -n "907	"; sleep .05
echo -n "911	"; 
```

### Added file `usr/local/bin/message.txt.asc` (948 bytes)

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA1


@1231507051321

The key is all around you.

Good luck.

3301


-----BEGIN PGP SIGNATURE-----
Version: GnuPG v1.4.11 (GNU/Linux)

iQIcBAEBAgAGBQJQ5MvrAAoJEBgfAeV6NQkPKSQQALEvCEvNMdGdMX9IogNfVRHJ
6ABGAtply7B/8XvGIZ+WDDsH81UJG9MtGsHs6tLgS61A37CJg4+/tmSDFbv5rqKe
yL2dUsPIaqybU6gnEwofllseo5iZbMFfY3C/rUCHLgjLXb66WX/0EMpPHIez07rV
9cME34WxDxDehmOiB/wxUBuBZEj+Zh/805pXxWD72j09GIE9lTOCWESO80IzQQmm
HT5NL8AQrwHzmccYbCtIfQ4rk1NJ1d6PeX0ZA7mfhk2pkiS+qXoCJ2omuQsPXj8v
Q8jR1qukQm1zoEXlmCO7MJOoGI8TaKhKXmAkh/hIK694rLFXMYZ0dT7NsSMNtq3T
VJ/aXj4T57GP8+ZZCUmEtbk+sMuz8md4Ari4AJ4eSZ/1voaHxMs9dIVLIBMnxq6y
yEnCcOL5NdKJzw0IHzuidWrpSIDNtiE2/I3yddUvNVl+8Cq54fCAyOnmHflgNjXB
tNoLp+p7b75fg0KJJ+njWe8YdjniM5LdEyFDNFRuo7KhbW/9K2verZ/tKWnQqiOT
XzJEPJuqv55FbCKqUrn4itvwEYV9lp5hDccUqti1yvF9QxBKstith401cenWtZBO
N+h9OShnDDZej3B7EgFUnJ2DNd3V5p7brzAJhd9xcmC2xmZ24wm3oOWDUrdwkWvD
Tl0607yjaRNMDTRT8qOW
=nZMh
-----END PGP SIGNATURE-----


```

## 4. Archive order

Shared entries in the same order as the stock image: **no**; 11.2% of neighbouring pairs kept.
Stored names start with "./": Cicada False, stock False.
A different order means Cicada rebuilt the archive from an unpacked folder (find | cpio) on their own file system.

## 5. Inode numbers stored in the Cicada image

* 1200 entries, inode numbers 134034 to 303158 (1200 different).
* 5.4% of neighbouring entries differ by exactly one; rank correlation with archive position -0.660.
* Untouched entries: inodes 134080 to 303158; rank correlation with the stock archive order 0.826.
  A value near 1 means the build machine handed out inode numbers in the order it unpacked the stock image,
  so the numbers of the files Cicada touched show when they were created relative to each other.

| Entry Cicada touched | Inode | Modified (UTC) | Position | Neighbour below | Neighbour above |
|---|---|---|---|---|---|
| usr/local/bin/cicada | 134034 | 2013-01-02 12:02:16 | below every untouched entry | - | usr/local/bin/prime_echo |
| usr/local/bin/prime_echo | 134036 | 2012-12-30 00:31:01 | below every untouched entry | usr/local/bin/cicada | usr/local/bin/message.txt |
| usr/local/bin/message.txt | 134039 | 2013-01-03 00:08:57 | below every untouched entry | usr/local/bin/prime_echo | usr/local/bin/message.txt.asc |
| usr/local/bin/message.txt.asc | 134079 | 2013-01-03 00:08:46 | below every untouched entry | usr/local/bin/message.txt | var |
| etc/passwd | 140005 | 2012-12-27 09:19:16 | inside the untouched range | etc/protocols | etc/pcmcia/config.opts |
| etc/init.d/tc-config | 140030 | 2012-12-27 09:17:49 | inside the untouched range | etc/host.conf | etc/init.d/rcS |
| tmp/wisdom | 142199 | 2013-01-03 01:23:42 | inside the untouched range | lib/libuuid.so.1 | tmp/folly |
| tmp/folly | 175906 | 2013-01-03 01:25:10 | inside the untouched range | tmp/wisdom | var/log |
| usr/local/bin | 180272 | 2013-01-03 00:08:57 | inside the untouched range | usr/local/tce.installed | usr/local/lib |
| etc | 180284 | 2012-12-27 09:19:16 | inside the untouched range | bin | etc/skel |
| etc/init.d | 180290 | 2012-12-30 00:00:02 | inside the untouched range | etc/profile.d | etc/init.d/services |
| tmp | 180295 | 2013-01-03 01:25:10 | inside the untouched range | home/tc | run |

* Cicada compression: gzip MTIME 2013-01-04 04:18:33, XFL 0, OS 3, name None; zlib reproduction: none.
* stock compression: gzip MTIME 2012-12-22 16:25:50, XFL 2, OS 3, name 'core.cpio'; zlib reproduction: none.
* Cicada build folder device numbers (major:minor, count): 8:1 (1201).

