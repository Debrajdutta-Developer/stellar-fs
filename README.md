# StellarFS

StellarFS is an experimental C11 in-memory block-device and filesystem-structure prototype. It explores block allocation, a small fixed-capacity path index, basic file read/write operations, run-length encoding, and a journal-shaped record format.

## Implemented components

- A heap-allocated memory-backed block device; this is not a host-disk image driver.
- A superblock and allocation bitmap stored in the memory-backed device.
- A small fixed-capacity path-to-inode index (four entries in the current implementation), not a scalable B+Tree.
- File data split across fixed-size blocks, with simple RLE attempted on each chunk.
- Basic journal record writing; the current recovery routine does not replay transactions.
- Unit tests for formatting, allocation, basic file write/read, and deletion.

## Build and test

Use the repository Makefile:

```bash
make all
./bin/test_engine
./bin/test_integration
```

The CLI examples depend on the command syntax implemented in `src/main.c`; inspect that file before running them.

## Security, integrity, and durability limitations

- The function named `sfs_sha256()` is currently a non-cryptographic placeholder, **not SHA-256**. The stored digest must not be treated as a security or integrity guarantee.
- The journal recovery function currently scans journal slots but does not replay or validate transactions.
- The index is a fixed four-entry structure, not a balanced on-disk B+Tree.
- The implementation does not provide copy-on-write, reference-counted deduplication, sparse-file semantics, transactional atomicity, or crash-safe persistence.
- The device exists only in process memory; freeing the device or exiting the process loses all data.
- The current compression flag is stored at inode scope, so mixed compressed/uncompressed chunks need additional format work before general use.

Use only disposable test data. StellarFS is a systems-programming research prototype, not a production filesystem or durable storage system.

## Repository layout

- `src/engine.c`, `src/engine.h`: in-memory block device and filesystem routines
- `src/main.c`: command-line harness
- `tests/`: unit and integration tests
