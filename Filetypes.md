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

On further inspection, it's a "Header" file for a multipart BIG.

- The HDR contains just the TOC, but seemingly no filenames.
- The associated PBK is the data this header is for.
- There may be an additional PBK? not sure what for.

e.g. `PHRS.HDR` `PHRS.PBK` `TYPE.PBK` seem to all be linked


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

Think this is just the one file: `AISEQS.TBI`. AI Sequences, maybe? Weird file format though, maybe opcodes?

## MO

This it's just the one file: `ANIM.MO`. Presumably animation data. Might be a `BIG` file in disguise.

## W

## WE

## WF

## WG

## WI

## WJ

## WS

Note to self: are these `Wx` files language related, where `x` is a letter for language?

## DBI

Localised string resource files, of a sort. These are all "FCDB" files, which seems to be "Football Club DataBase". There's one for each language on the disc (corresponds to other language related files). Contains strings of all the teams, and groupings (e.g. International regions, or club leagues).

"FCDBP" seems to contain player names in a similar manner. Strangely there are only English and Japanese files for these though.

## BIN

Lots of strings! There are files for each language. Basically string resources for throughout the game. e.g.

- "Disk error, Settings not saved."
- "Not enough memory to run FIFA RTWC '98. Please make sure you have enough memory for system swap file."
- "%s is declared the Winner."
- "Sorry, %s can no longer Qualify for the Final Round of The World Cup."

etc.

## VIV

looks like a legit `BIG` file with a different extension. My BIG decoder is happy with it, contains `FMT` files...

## FMT

## ALL

Looks like an encoded `BIG` file. Nonsense before the 4 byte identifier, but I can make out fragmented filenames near the start e.g. `arro.fs..h` sure looks like it should be an `.fsh` file...

## PAK

Some of them have the `BIGF` identifier hanging around, but again they seem to be encoded.

## BIG

A common EA archive format, used in many games in the 90's and 00's. Simple binary structure, easily decoded.

## PC

Found in some of the archive files. I suspect these are 3d model data.

## FSH

A common EA image archive format? Seems to have been used in several EA Sports games. An editor is available which seems to work for the FIFA 98 files. Seem to have been made in XSI (Autodesk) SOFTIMAGE.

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