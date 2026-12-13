# Auto Flow model mirror

A second copy of every file on the `models-1` release of
[Alalkipgen/Auto-Flow](https://github.com/Alalkipgen/Auto-Flow), with the same names, sizes and
SHA-256, on this repository's own `models-1` release. Auto Flow tries a model file here (`mirror`
in its `config/models.json`) when the main copy cannot be downloaded, and checks the same SHA-256
either way, so a takedown or outage of the main repository does not stop on-device features.

`Sync` copies every file of the main `models-1` release that is missing here, checking its size
and the SHA-256 GitHub keeps for that release file first, then checks that every file is here
with the same SHA-256. It runs by hand (Actions → Sync → Run workflow) and every Monday.

Each file keeps its own licence; see the main repository's `docs/THIRD-PARTY.md`.
