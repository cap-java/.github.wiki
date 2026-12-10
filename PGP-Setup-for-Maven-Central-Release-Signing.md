
# PGP Setup for Maven Central Release Signing

This guide walks you through generating a PGP keypair and registering it with the release pipeline so signed artifacts can be deployed to Maven Central.

The pipeline (`.github/workflows/release.yml` → `.github/actions/deploy-release/action.yml`) consumes three GitHub environment secrets:

| Secret            | Used as                           | Format                            |
| ----------------- | --------------------------------- | --------------------------------- |
| `PGP_PUBKEY_ID`   | `-Dgpg.keyname`                   | 16-hex long key ID                |
| `PGP_PRIVATE_KEY` | piped into `gpg --batch --import` | ASCII-armored private key block   |
| `PGP_PASSPHRASE`  | `-Dgpg.passphrase`                | the passphrase you set on the key |

Each team generates their own keypair - keys are personal even though the UID email is shared.

## Prerequisites

- macOS with GnuPG installed: `brew install gnupg` (verify with `gpg --version`).
- Repo admin rights on the target GitHub repository (to add environment secrets).
- Access to (or a teammate with access to) the `cap@sap.com` mailbox for keyserver UID confirmation.

## 1. Generate the keypair

```bash
gpg --full-generate-key
```

Answer the prompts:

| Prompt      | Answer                                                                         |
| ----------- | ------------------------------------------------------------------------------ |
| Kind of key | `1` (RSA and RSA)                                                              |
| Keysize     | `4096`                                                                         |
| Valid for   | `2y`                                                                           |
| Confirm     | `y`                                                                            |
| Real name   | your team name                                                                 |
| Email       | `cap@sap.com`                                                                  |
| Comment     | leave empty                                                                    |
| Confirm UID | `O` (Okay)                                                                     |
| Passphrase  | a strong one - **store it in your password manager**; this is `PGP_PASSPHRASE` |

GnuPG asks you to "move the mouse / use the disks" while it gathers entropy. Keep typing or moving until it returns. Final output looks like:

```
pub   rsa4096 YYYY-MM-DD [SC] [expires: ...]
      <40-hex fingerprint>
uid                      <team-name> <cap@sap.com>
sub   rsa4096 YYYY-MM-DD [E] [expires: ...]
```

## 2. Get the long key ID

```bash
gpg --list-secret-keys --keyid-format=long cap@sap.com
```

Output:

```
sec   rsa4096/487C4BCF1215A766 ...
      8AA8E3207DA782DE58CD740A487C4BCF1215A766
uid   ...
```

The 16 hex chars after `rsa4096/` on the `sec` line are your long key ID. That value is `PGP_PUBKEY_ID`. You will need it in Step 3 and 4.

The 40-hex string on the line below is the full fingerprint - keep it handy for the keyserver lookup in step 5b.

## 3. Export the ASCII-armored private key

The pipeline imports the key with `gpg --batch --passphrase ... --import`, which expects the **ASCII-armored** form (BEGIN/END block).

`cd` somewhere outside any git working tree (your home directory is fine):

```bash
cd ~
gpg --armor --export-secret-keys <LONG_KEY_ID> > private-key.asc
```

It will prompt for your passphrase via pinentry.

Sanity-check:

```bash
head -1 private-key.asc   # -----BEGIN PGP PRIVATE KEY BLOCK-----
tail -1 private-key.asc   # -----END PGP PRIVATE KEY BLOCK-----
wc -l   private-key.asc   # ~108 lines for RSA 4096
```

The full content of this file becomes the `PGP_PRIVATE_KEY` secret value.

> Never commit `private-key.asc`. Step 7 wipes it.

## 4. Upload the public key to `keys.openpgp.org`

Maven Central verifies signatures against this keyserver.

```bash
URL=$(gpg --armor --export <LONG_KEY_ID> | curl -sS -T - https://keys.openpgp.org | awk '/^https:/{print; exit}')
echo "$URL"
open "$URL"
```

> The verification URL returned by `keys.openpgp.org` expires after a few minutes. Open it **immediately** - that is why we capture and `open` it in one shot. If you get _"Upload session expired"_, just run the block above again.

On the page:

1. You'll see your UID `cap@sap.com` listed.
2. Click **"Send verification email"**.
3. Whoever has the `cap@sap.com` mailbox opens the link in the email (check spam if it doesn't show up). The UID becomes searchable by email after that.

The UID confirmation is **not required for Maven Central** - it does fingerprint-based lookup, which works either way. It just makes `https://keys.openpgp.org/search?q=cap@sap.com` resolve. For a release-signing key it's still recommended for discoverability and audit.

## 5. Verify

### 5a. Local sign + verify

```bash
echo "release-signing test" > /tmp/sigtest.txt
gpg --armor --detach-sign --local-user <LONG_KEY_ID> /tmp/sigtest.txt
gpg --verify /tmp/sigtest.txt.asc /tmp/sigtest.txt
```

Expected: `gpg: Good signature from "<team-name> <cap@sap.com>"`.

A `[ultimate]` marker is normal for your own key. The "key is not certified with a trusted signature" warning, if shown, is also fine - Maven Central doesn't use your local trust db.

### 5b. Confirm the keyserver has it (fingerprint lookup)

```bash
curl -sI "https://keys.openpgp.org/vks/v1/by-fingerprint/<FULL_FINGERPRINT>" | head -1
```

Expected: `HTTP/2 200`. A `404` means the upload didn't stick - repeat step 4.

### 5c. Optional - confirm the passphrase the secret will hold

If you want zero ambiguity that what you'll paste into `PGP_PASSPHRASE` actually works in batch mode:

```bash
echo "ping" | gpg --batch --pinentry-mode loopback --passphrase 'YOUR_PASSPHRASE' \
  --local-user <LONG_KEY_ID> --armor --detach-sign
```

If a signature block is printed (no `Bad passphrase`), the value is correct.

## 6. Add the GitHub environment secrets

In the target repository:

`Settings` → `Environments` → `release` → `Add environment secret`.

Create the `release` environment first if it doesn't exist (this is also where you can add required-reviewer protection - recommended for release deploys).

| Name              | Value                                                         |
| ----------------- | ------------------------------------------------------------- |
| `PGP_PUBKEY_ID`   | `<LONG_KEY_ID>` - 16 hex chars, no `0x`, no spaces            |
| `PGP_PRIVATE_KEY` | full content of `~/private-key.asc`, BEGIN/END lines included |
| `PGP_PASSPHRASE`  | the passphrase you set in step 1                              |

Copy the private key without manual editing:

```bash
pbcopy < ~/private-key.asc
```

Paste straight into the secret value field. GitHub preserves the newlines, which `gpg --batch --import` needs.

## 7. Cleanup

```bash
rm -P ~/private-key.asc
```

`rm -P` overwrites with multiple passes before unlinking (macOS). The exported secret-key file should never sit on disk longer than necessary.

Keep these in your password manager:

- the passphrase
- the long key ID + full fingerprint (for future re-uploads or rotation)

## Rotation

Keys expire after 2 years. About a month before expiry, either:

- Extend the existing key: `gpg --edit-key <LONG_KEY_ID>` → `expire` → `2y` → `save`, then re-export the private key (step 3) and update the `PGP_PRIVATE_KEY` secret. The keyserver picks up the new expiry automatically next time you re-upload (step 4).
- Or generate a fresh keypair from step 1, upload the new public key, and update all three secrets.
- Revoke the old key in case it is still valid but compromised!!

## Troubleshooting

| Symptom                                                 | Likely cause / fix                                                                                                               |
| ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `keys.openpgp.org`: _Upload session expired_            | The verification token timed out. Re-run the step 4 one-liner - it opens the URL immediately.                                    |
| Pipeline: `gpg: ... no such key` during deploy          | `PGP_PUBKEY_ID` is wrong or the public key not on the keyserver yet. Re-check step 2 and step 5b.                                |
| Pipeline: `gpg: ... BAD passphrase`                     | `PGP_PASSPHRASE` mismatch. Re-test locally with the step 5c one-liner.                                                           |
| `keys.openpgp.org/search?q=cap@sap.com` returns nothing | UID not yet email-confirmed. Re-open the verification URL or check the `cap@sap.com` inbox/spam. Fingerprint lookup still works. |



# Revoking a Key

## Generate a revocation certificate (important: do this in advance)

Recommended immediately after creating the key:

gpg --output revoke.asc --gen-revoke KEY_ID

Example:

gpg --output revoke.asc --gen-revoke 1234ABCD5678EFGH

Then:

choose a revocation reason
optionally add a comment
confirm and sign the revocation certificate

Store revoke.asc securely offline (vault).

## Revoke the key

If the key is compromised or should no longer be used:

gpg --import revoke.asc

This marks the key as revoked in your local keyring.

## Publish the revocation

So others can see that the key has been revoked.

Upload to a keyserver
gpg --send-keys KEY_ID

Or explicitly:

gpg --keyserver keyserver.ubuntu.com --send-keys KEY_ID