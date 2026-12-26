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
| [geth.fast.141600000.tar.zst](https://complete.snapshots.48.club/geth.fast.141600000.tar.zst) | `45fdfeba0519caed960557c76b6e9153` | 505.60G |
| [geth.full.141600000.tar.zst](https://complete.snapshots.48.club/geth.full.141600000.tar.zst) | `2ccfe6f03086e1f9795743e0d10b3ed3` | 1510.10G |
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
