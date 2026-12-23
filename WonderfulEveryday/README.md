# Wonderful Everyday Binary Templates

This folder contains binary templates for Wonderful Everyday (Subarashiki Hibi, English release) game files. The game uses the BGI / Ethornell engine, so they can be a starting point for other games on that engine.

## Templates

- **WonderfulEveryday_ARC20.bt** - Parses BURIKO ARC20 archive files (.arc). File data that starts with `DSC FORMAT 1.00` is compressed and is not decoded.
- **WonderfulEveryday_Script.bt** - Parses compiled scenario scripts (`BurikoCompiledScriptVer1.00`, no file extension): header, code words and string pool. The scripts in `Script/CVTD` open directly; the ones inside archives must be decompressed first.
