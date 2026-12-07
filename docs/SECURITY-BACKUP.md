# Backup and Key Security

> This document defines the **backup policy** and does not cover operational script changes. It only describes the security boundaries and rules to follow.

## Current State

- `credentials.json` / `trash.json` can enable at-rest encryption (`encrypt_credentials_at_rest` configuration).
- The encryption key, `.at_rest.key` (32 bytes, 0600), is stored in a separate file (`src/common/secret_store.rs`) **in the same directory** as the credentials file.
- Data location: on Linux, the cwd/executable directory logic is used (by default, the directory containing `credentials.json`); on Windows, it is `<exe>/KiroStudio-data/`.

## Core Risk: Including the Key and Ciphertext in the Same Backup Package Means a Backup Leak Exposes All Credentials

At-rest encryption assumes that copied ciphertext cannot be decrypted by itself. However, an **entire-directory backup** includes `.at_rest.key` together with the ciphertext. In that case, encryption provides no effective protection: a leaked backup allows all access tokens, refresh tokens, API keys, and proxy passwords to be decrypted and reused.

## Rules

1. **The key must be kept separate from credential backups.** A backup package may contain `credentials.json` (ciphertext), but `.at_rest.key` must be stored separately, such as in a password manager, and must never be included in a credential backup package.
2. **Backup scripts must exclude `.at_rest.key`**. If an existing backup script packages the entire directory, add the exclusion before creating the backup.
3. **If the key is lost, the ciphertext can never be decrypted.** Before deleting or migrating the key, export the **plaintext** credentials through the Settings page, then import them again. The export uses plaintext and is unrelated to at-rest encryption.
4. **Windows has no ACL protection**: under NTFS restrictions, tightening the key file permissions is a no-op, and any local process can read the file. Before creating a backup, always confirm whether `.at_rest.key` is included in the package.

## Leak Scenario Comparison

| Scenario                                                                                 | Compromised | Description                                                                  |
|------------------------------------------------------------------------------------------|-------------|------------------------------------------------------------------------------|
| Ciphertext file copied or sent by mistake                                                | No          | Machine binding and key separation prevent decryption                        |
| Entire-directory backup, disk repair, or accidental package transfer (including the key) | **Yes**     | The key and ciphertext are in the same package, equivalent to plaintext      |
| Read by a local process (Windows or a process under the same account)                    | Yes         | Design boundary: at-rest encryption does not protect against local attackers |

## Related Files

- `src/common/secret_store.rs` — at-rest encryption implementation and key file management
- `src/model/config.rs` — `encrypt_credentials_at_rest` toggle
- Frontend adminKey session storage details: `admin-ui/src/lib/storage.ts` (sessionStorage, cleared when the tab closes).
