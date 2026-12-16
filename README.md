# *bsc-snapshots*

- *[Snapshots](#snapshots)*
- *[Incremental Snapshots](#incremental-snapshots)*
- *[User Guide](#user-guide)*
## Snapshots

Snapshots of the BSC mainnet, containing complete block data, suitable for quickly starting a node.

*Startup requires flags or environment variables provided in data.json.*

*Geth Snapshots are compatible with Geth v1.8.2 and above.*

| File | md5 | Size |
| --- | --- | --- |
| [geth.fast.139680000.tar.zst](https://complete.snapshots.48.club/geth.fast.139680000.tar.zst) | `9e8a7093a89f4244e5063c5a03d30bfa` | 504.56G |
| [geth.full.139680000.tar.zst](https://complete.snapshots.48.club/geth.full.139680000.tar.zst) | `c0b1a6c1bb145634d6a62fbabc25a070` | 1496.67G |
| [reth.fast.139426088.tar.zst](https://complete.snapshots.48.club/reth.fast.139426088.tar.zst) | `87e16224f50e38a72625b3108eaef566` | 750.33G |
| [reth.full.139426134.tar.zst](https://complete.snapshots.48.club/reth.full.139426134.tar.zst) | `ec53e1f3b80e93c5862d20f3ff39cc2d` | 1,026.34G |


### User Guide

```bash
# Using 48Club snapshots for the first time
# Install dependencies, using Debian 12 as an example
sudo apt install -yfqq aria2 zstd pv openssl tar screen
# Download the snapshot
aria2c -s4 -x4 -k1024M -o snapshot.tar.zst $SNAPSHOT_URL
# Optional: Verify file integrity
pv snapshot.tar.zst | openssl md5
# Extract the snapshot
pv snapshot.tar.zst | tar --use-compress-program="zstd -d --long=31" -xf -

# Stop the node
killall -9 geth ## or killall -9 erigon
# Start the node, the flags parameters can be obtained from the data.json file.
geth --datadir=$new_snapshot_path $flags...
```
