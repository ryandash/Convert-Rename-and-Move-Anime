# Convert-and-Move-Anime

Interoplate anime to 48fps using rife and upscale anime to 4k in vapoursynth, Renaming the anime using MyAnimeList search results and moving the anime into proper subfolders to allow Plex or Jellyfin to auto add the anime.

## Script autoconvert.bat

- Given an anime video, interpolate to 48fps and upscale to 4k using vapoursynth
- Use Python script to extract anime title and season using anitopy, then search anilist using the full title
- Use AniList to identify the correct anime title, season, and episode for a given anime
- Make a full path directory and create the necessary folders for Jellyfin or Plex using Python
- Use ffmpeg with vapoursynth script to upscale to 4k and interpolate to 48fps outputting as an mp4 file
- Clean up downloads by deleting all empty folders

---

#### Final result:

    [Anime Folder]
        [Season]
            [anime mp4 file]
            [anime subtitle files]

---

### Scripts can be simplified and improved but should work as is for common downloaded anime episodes **WITH** changes to directory information.

### The variable `%UserDirectory%` can be changed to the `%UserProfile%` path on Windows which is the common location for documents and downloads.

### Suggestions on how to improve the scripts are welcome and appreciated, but I rarely visit this repository so do not expect any quick responses.

---

## Dependencies:

- [VapourSynth](https://www.vapoursynth.com/doc/installation.html)
  VapourSynth Plugins to put in vs-plugins (script is made for NVIDIA GPU) (already included in repo)
  - [LSMASHSource](https://github.com/HomeOfAviSynthPlusEvolution/L-SMASH-Works/releases/)
  - [libvs_placebol](https://github.com/Lypheo/vs-placebo/releases)
  - [vs-miscfilter](https://github.com/vapoursynth/vs-miscfilters-obsolete/releases/)
- [FFmpeg](https://github.com/BtbN/FFmpeg-Builds/releases)
- [NVEnc](https://github.com/rigaya/NVEnc/releases)
- [Python](https://www.python.org/downloads/)
- [VS-DRBA (upstream)](https://github.com/routineLife1/VS-DRBA) — installed from the original repository via `vapoursynth-portable/requirements.txt`, rather than the former ryandash fork.
- Anime4k shaders can be downloaded from repository or directly from [Anime4k](https://github.com/bloc97/Anime4K) (Shaders in repository are the original anime4k shaders merged together into 1 file for each mode for simplicity)

## Instructions:

1. Clone Repository
2. Move autoconvert.bat and new_anime_name_directory.py into Documents folder
3. Get VapourSynth portable into Documents folder
4. Get and extract DLL files for LSMASHSource and vs-miscfilter into vs-plugins folder (old versions can be found in cloned repo)
5. Download FFmpeg and extract bin folder contents into vapoursynth-portable folder
6. Download NVEncC\_#_x64.7z and extract contents into vapoursynth-portable folder
7. Download and install Python
8. Run `Setup.bat`
9. Add environment path variable UserDirectory=%UserProfile%
10. Move an anime video into your downloads folder
11. Run autoconvert.bat
