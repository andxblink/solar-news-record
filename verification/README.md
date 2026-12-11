# Verify this record

The initial commit of this repository is the signed root of the record. Later commits add editorial events and timestamp evidence. An event records when the work happened. The Git commit date records when the event entered this archive.

The publisher's ED25519 signing key is in `verification/signers`. Compare its fingerprint with a copy obtained independently from the publisher. From the repository root, verify a commit and the checked-out files with these commands.

```sh
git -c gpg.format=ssh -c gpg.ssh.allowedSignersFile=verification/signers verify-commit HEAD
sha256sum --quiet -c manifest.sha256
```

Each release JSON in `releases/` has a detached proof in `timestamps/`. One release number covers both the German and the English site. The timestamp index gives the target file, its SHA-256 and the latest verification result. A pending receipt means a calendar accepted a commitment. An anchored entry identifies the Bitcoin block whose Merkle root matches the proof. Its block time establishes that the file existed by then.

With the OpenTimestamps client and a synchronized Bitcoin node, run this command for an edition, for example main-01.

```sh
ots verify -f releases/main-01.json timestamps/main-01.json.ots
```

A pending receipt may need time before independent verification succeeds. The publisher periodically upgrades and verifies these proofs.
