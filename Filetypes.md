This page is an overview for the filetypes found on the FIFA 98 disc.

The following directories are ignored as they are (or shouldn't be?) of interest to the actual game.

- `AUTORUN`
- `DIRECTX5`
- `INSTALL`
- `SETUP`

Additionally some files in the root of the disc are of no interst to the game itself:

- `AUTORUN.EXE`
- `AUTORUN.INF`
- `INSTALL.SKU`
- `AUTORUN.TRE`

## PBK

These look like encoded `BIG` files. The FIFA98 PBK's seem to have a padded start, with several zero bytes before the `BIGF` header. However the rest of the header does't seem as clear as regular BIG files (can't spot the TOC filenames anywhere), so I assume they're encoded somehow.

## BNK

Have a 4 byte header `BNKl`. Assuming for onw they Bink video files, often with only an audio track.

## CRD

4 byte header `CRDl`.

## ASF

These appear to be standard `.asf` audio files - at least standard enough that Media Player Classic can play them without any help. The iconic Blur and Crystal Method tracks are contained within.

## HDR

This appears to be an encoded `BIG` file.

## INF

Annoyingly, not a text-based Windows Information file. However seems to be very minimal as a binary file. Some nonsense bytes and then a version string? in the form `Vx-y-z` like the `VER.DAT` files.

## DAT

### `VER.DAT`

These are dotted around the place. They're binary files that contain a simple character string:

`$FIFAVER$Vx-y-z` where `x`, `y` and `z` are numbers.

They seem to version assets? But the versions differ from asset folder to folder on my retail disc.

## CFG

config files, probably only for network stuff? in the `COMM` folder. Binary, sadly.

## TBI

## MO

## W

## WE

## WF

## WG

## WI

## WJ

## WS

Note to self: are these `Wx` files language related, where `x` is a letter for language?

## DBI

## BIN

## VIV

## ALL

## PAK

## BIG

A common EA archive format, used in many games in the 90's and 00's. Simple binary structure, easily decoded.

## FSH

A common EA image archive format? Seems to have been used in several EA Sports games. An editor is available which seems to work for the FIFA 98 files.

## DCT

A common EA "video format". Really it's a custom header with Sony MDEC video and ASF audio tracks. MPC-HC couldn't play the MDEC by itself, so will need to learn how to decode that, but hey, PSX emulators exist, so I imagine it's fairly well documented.

## DLL

Windows Dynamic Link Library. The only one of significance to the game should be `EACSND.DLL`.

## ICO

Standard Icon.

## EXE

The game executable.

## No extension

The following files have no extension:

- `AUDIO/CRWD/CROWD`
  - This appears to be some inadvertently saved output from a developer's command line...
  - it's plain text and reads:
```

 Volume in drive C is COMM       
 Volume Serial Number is 3441-1201
 Directory of C:\fifa98.pc\source\audio\crwd

                      137,363,456 bytes free
```
- `COMMON/AUDATA`