# Auto Flow model mirror

A second copy of every file on the `models-1` release of
[Alalkipgen/Auto-Flow](https://github.com/Alalkipgen/Auto-Flow), with the same names, sizes and
SHA-256, on this repository's own `models-1` release. Auto Flow tries a model file here (`mirror`
in its `config/models.json`) when the main copy cannot be downloaded, and checks the same SHA-256
either way, so a takedown or outage of the main repository does not stop on-device features.

The list is the main repository's `.github/models-mirror.txt` (`<name> <bytes> <sha256> <source>`).
`Sync` copies every listed file that is missing here from the main `models-1` release, checking
its size and SHA-256 first. It runs by hand (Actions → Sync → Run workflow) and every Monday.

Each file keeps its own licence; see the main repository's `docs/THIRD-PARTY.md`.
