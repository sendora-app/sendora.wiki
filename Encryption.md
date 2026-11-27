Sendora encrypts its databases with SQLCipher, a tenant's personal data and share details additionally per column under keys the tenant can rotate, and share files under a key derived from the external database key.

The full description (key hierarchy, what is encrypted, key rotation, backups and re-keying, tenant-supplied keys in the Cluster flavour, file format) is in the repository:

- [docs/ENCRYPTION.md](https://github.com/sendora-app/sendora/blob/main/docs/ENCRYPTION.md)
- [docs/FILE-FORMAT.md](https://github.com/sendora-app/sendora/blob/main/docs/FILE-FORMAT.md)
- [docs/THREAT-MODEL.md](https://github.com/sendora-app/sendora/blob/main/docs/THREAT-MODEL.md)
- Restoring a tenant-supplied key: [docs/cluster/TENANT-KEY-RESTORE.md](https://github.com/sendora-app/sendora/blob/main/docs/cluster/TENANT-KEY-RESTORE.md)
