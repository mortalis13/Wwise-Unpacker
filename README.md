# Wwise-Unpacker

Extractor for game audio files with Wwise format -> PCK and BNK

Main project readme: https://github.com/Vextil/Wwise-Unpacker/blob/master/README.md

## Changes
- added **unpack_wav** script for uncompressed audio
- removed unpacking to OGG
- updated tools versions for [**quickbms**](https://aluigi.altervista.org/quickbms.htm) and [**vgmstream**](https://github.com/vgmstream/vgmstream)
- reorganized scripts structure
- correctly set extensions for WEM and WAV files

## Usage
- put PCK/BNK files into **Game_Files**
- launch **unpack_wav.bat** or **unpack_mp3.bat** (double click or run from Command Line)
- check **dest_wav** or **dest_mp3** for the extracted audio files
