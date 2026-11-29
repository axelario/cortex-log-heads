<!-- Copyright © 2017–2026 AXELARIO SAS. All rights reserved. -->

# Cortex key log — public checkpoint mirror

Every hour, Cortex Server commits the latest checkpoint of its key transparency log, with the independent witnesses' cosignatures, to the file [`checkpoint`](checkpoint) in this repository. The repository is hosted by GitHub, not by Cortex Server, so its history is an outside record anyone can compare with what they are shown: a server showing different logs to different people would leave two checkpoints that cannot belong to one log.

- The log: `https://cortex.axelar.io/log/checkpoint` and its tiles under `https://cortex.axelar.io/log/tile/` (C2SP *tlog-checkpoint*, *tlog-tiles*).
- The log's key, the witnesses' keys and a checker anyone can run: [cortex.axelar.io/security#check-the-log](https://cortex.axelar.io/security#check-the-log).
- How to check it yourself, step by step: [Check the key log yourself](https://cortex.axelar.io/help/security/check-the-key-log-yourself).

Nothing here is secret or personal: a checkpoint holds the log's origin, its size, its root hash and signatures — no address, name, key or content.
