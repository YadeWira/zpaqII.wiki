# Extensions

The archive format is still exactly 7.15's, so plain zpaq reads everything
zpaqII writes. These options add behaviour, never bytes.

## `-turbo [N]` / `-noturbo`

Cut and hash large files in N threads (default: as `-t`). The fragments — and
so the archive — are exactly the ones the serial loop produces: each worker
scans a range from scratch and its chain is adopted only when it meets the true
chain at a real fragment boundary.

## `-strict`

Command-line errors exit 2 with a message instead of 7.15's usage-and-1 or
silent 0: unknown option or command, misplaced word, missing archive, bad value
for a switch.

## `-715`

Pin 7.15 behaviour and bytes: clears `-strict`, disables `-turbo`, whatever the
argument order. It is the switches' way of saying "I want the old program".

## `-hash` and `check`

`add -hash` appends one ordinary file to the transaction, `VFILE-hash.txt`:

```
zpaqII-hash 1
9d4f5b5ee638fae0 7fecea30 21da5a2a...665357 3000 b.bin
9aef726234150571 3d5cf7ee d9f86d34...a844e210 4 a.txt
```

`<xxh64> <crc32> <sha256> <size> <name>`. Because it is an ordinary file, 7.15
lists and extracts it like any other.

`check archive` decompresses everything and compares each file with that list
**without writing anything to disk** (the extractor's output stream hashes
instead). Exit codes: 0 all match, 1 a mismatch, 2 the archive carries no list.
The report names the digest that failed, cheapest first (size, CRC-32, XXH64,
SHA-256).

* `check archive -savelist F` exports the list to a plain text file.
* `check archive -checklist F` verifies against an external list instead.

A file the list does not mention is reported with `?` and does not fail the
check: the list describes one transaction, and an archive updated later without
`-hash` has files it cannot know about.
