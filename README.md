# Trenalis daily fingerprint

Each file in `anchors/<year>/<day>.json` holds one day's fingerprint of the Trenalis record: the Merkle root over every
file the record stored that day (each history table's rows of the day, exported, and every raw source file kept that day),
how many files it covers, the root of the day before, and when the root was made. Trenalis makes the root on the night
after the day (UTC) and commits it here the same night, so a root cannot be changed afterwards without the change showing:
in this repository's history, and in the next day's file, which names it.

Anyone holding a file from Trenalis, with its inclusion proof, can check that it was in the record on its day, unchanged:
the proof gives the file's SHA-256 and the path from its leaf to the root published here.

Method (RFC 6962, as Certificate Transparency): leaf = SHA-256(0x00 || the file's SHA-256 (32 bytes) || its path in the
store (UTF-8)), leaves in path order; node = SHA-256(0x01 || left || right); a tree of n leaves splits at the largest power
of two below n; an empty day's root is SHA-256 of nothing. A file's commit date is when it was published: a root published
later than the night after its day (the first ones, from 19 October 2026, were made each night and published together when
this repository was set up) proves only that it has not changed since it was published.

**Timestamps.** Beside each day's file is an OpenTimestamps proof, `anchors/<year>/<day>.json.ots`. It proves that the file,
byte for byte, existed when a given Bitcoin block was mined, and it rests on Bitcoin alone. Trenalis stamps each file within
hours of publishing it, through the public OpenTimestamps calendars; the proof is complete a few hours later, once a calendar
has put it in a Bitcoin block. To check one, put the file and its proof in one folder and run `ots verify <day>.json.ots` (the
OpenTimestamps client), or open both at opentimestamps.org. The files from 19 October to 28 November 2026 were stamped on 29
November 2026, so their proofs date them only from then; this repository's history shows when each was first published.

**Reports Trenalis issues.** From 30 November 2026, each file of each report Trenalis issues is also in the root of the day it
was issued, as a leaf made from a salted hash of the file: leaf = SHA-256(0x00 || h || "issued_report/" + h in hex), where h =
SHA-256(salt || SHA-256(file)) and the salt is 32 random bytes. Only someone holding the file and its salt can say which leaf
is theirs; the leaves tell no one else anything. Such a day's file says so in its method.
