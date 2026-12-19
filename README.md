# ExplorerFocus — model files (copy)

Unmodified copies of the third-party model files that [ExplorerFocus](https://github.com/NuneX-mBrothers/ExplorerFocus)
downloads on first use (voices, translation, speech recognition, the camera background). They are the assets of the release
**models-3**; the releases **models-2** and **models-1** stay for the earlier versions of the app.

ExplorerFocus always downloads from the **original source first** (Hugging Face, NuGet, GitHub). Only when that site is
blocked on the user's network does the app **offer** these identical copies instead, and the user decides. Every file is
checked against the SHA-256 fingerprint fixed in the app; a file that doesn't match is deleted.

- Each file is named `<model>--<original file name>`. Files over 2 GB are split into parts (`.parte1`, `.parte2`); joined
  in order, they are byte for byte the original file.
- The source, licence, size and SHA-256 of every file are listed in the release notes.
- All licences are permissive (MIT or Apache-2.0). The notices and full texts are in [LICENSES.txt](LICENSES.txt).

There is no code in this repository.
