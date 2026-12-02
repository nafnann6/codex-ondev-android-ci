# Android hosted builder

Standard public GitHub-hosted Ubuntu runners build Codex ondev Android.
Application source and rootfs are fetched from a private input repository using
an Actions secret. Signing material is created only in the runner temporary
directory. Artifacts and native caches are encrypted with AES256 via GnuPG;
the decryption key is held by the owner and in Actions secrets.

Only manual workflow dispatch is enabled. The workflow accepts a private source
archive name and SHA256. Debug APKs are slim; release AABs contain the rootfs.
The build verifies package IDs, ARM64 ABI, rootfs hash and signing certificates
before uploading encrypted artifacts. No Play upload is performed.
