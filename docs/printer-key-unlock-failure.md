# Printer key unlock failure

When this boot cannot open `printer_dlt_private_key.enc`, keep the file and tell the user to re-pair. Do not mint a replacement key unless the user is pairing.

## What happened

On 2026-11-14, printer `d9a35e31-5ffe-4f50-8aaf-6704456d7a84` (marketplace name **Mercury**) failed prints with `Printer private key not loaded`.

The printer login token in `printer_token.json` was valid. The failure was the X25519 key that decrypts G-code.

A system package update changed the hardware fingerprint that seals the key. On the 08:19 Moonraker boot:

1. `_load_dlt_private_key()` found `printer_dlt_private_key.enc` and could not open it.
2. `_decrypt_private_key()` returned an empty string. AES-CBC does not report a wrong key, and `decrypted_padded[:-padding_length]` is empty when the padding byte is `0` (`[:-0]` is `[:0]`). The caller treated that as "no key" and did not log an exception.
3. `integration.__init__()` ran before any later key existed, so `CryptoManager` stayed empty: `No DLT private key was loaded by AuthManager`.
4. On Klippy ready, `auth.initialize()` called `_ensure_dlt_keypair()`. That generated a new key and overwrote the file. The new public key was not sent to the marketplace, and `CryptoManager` was not updated.
5. Jobs stayed encrypted to the old public key. The running process had no private key.
6. Re-pairing stored the new public key. Pairing does not assign `CryptoManager`. A Moonraker restart at 08:46 loaded the new file (`Successfully loaded encrypted DLT private key`) and the next job printed.

## Fingerprint

`AuthManager._get_hardware_fingerprint()` hashes:

- `/etc/machine-id`
- `uuid.getnode()` (one MAC address; this can change when interface order changes, and it can be random when no MAC is available)
- `Serial` and `Hardware` lines from `/proc/cpuinfo`

`boot_id` was already removed because it changed every reboot. A package update that regenerates `machine-id`, or a kernel and network update that changes which MAC `uuid.getnode()` returns, makes the saved file unreadable. The Pi serial usually stays the same.

Stabilizing that fingerprint is out of scope for this change. This change stops a failed open from destroying the only copy of the key.

## Required behavior

### Automatic boot

If `printer_dlt_private_key.enc` exists and this boot cannot open it:

- Leave the file unchanged. Do not call key generation from `auth.initialize()` or `_ensure_dlt_keypair()`.
- Leave `CryptoManager` without a key.
- Record a key state of `locked` with a user-facing message: the printer key could not be unlocked, and this printer needs to be re-paired.
- Call Moonraker `server.add_warning()` with that same sentence so Mainsail shows it on the machine dashboard.
- Log one error that includes the path and the reason (`invalid padding` or the exception). Do not log key material.

If the file is missing, keep today's behavior: there is no key yet, and pairing may create one.

If the file opens, pass it to `CryptoManager` as today.

### Explicit re-pair

Re-pair and `register_printer` are the only paths that may replace the file.

When the user pairs or registers:

- Generate a new key, write `printer_dlt_private_key.enc`, and send that public key to the marketplace.
- Assign `integration.crypto_manager.dlt_private_key_ed25519` in that same process. Pairing must do this. Today only `integration.__init__()` and `register_printer()` assign it.
- Clear the `locked` state and the Moonraker warning.
- Re-pair under the existing printer name. `POST /api/register-printer` updates `printer_public_key` only when `printer_name` matches the row. A different name creates a second printer. The setup UI name for this incident is `Mercury`. `ZeroG Mercury 1.1` is manufacturer plus model.

### Print failure text

When a job reaches `_decrypt_to_memfd()` and the key is missing because of `locked`:

- Report `Printer key could not be unlocked. Re-pair this printer from the LMNT panel.`
- Keep the generic `Printer private key not loaded` text for a process that has never had a key file.

The website already shows the job `message`. That sentence is what the user sees on the failed job.

### Setup page

`GET /machine/lmnt_marketplace/status` gains:

```json
"key": {
  "state": "ready",
  "message": null
}
```

`state` is `ready`, `missing`, or `locked`. For `locked`, `message` is the same sentence as the Moonraker warning.

The status card at `/machine/lmnt_marketplace/ui` shows that message in the existing warning summary and leaves the pairing drawer open. This page is where the user fixes it after the Mainsail warning or the job error sends them there.

## Code

| Location | Change |
|---|---|
| `auth.py` `_decrypt_private_key` | Reject padding length outside `1..16`. Return `None` and log the reason. A wrong key must not become `""`. |
| `auth.py` `_load_dlt_private_key` | On a present file that does not open, set `self.key_state = "locked"` and return without falling through to "not found". |
| `auth.py` `_ensure_dlt_keypair` | Generate only when `key_state != "locked"`. A locked file is not "no key". |
| `auth.py` `initialize` | Do not generate a key when state is `locked`. Raise the Moonraker warning from here, after the server is available. |
| `auth.py` `start_pairing` and `register_printer` | Explicit user action. Generate, save, publish the public key, assign `CryptoManager`, clear `locked`. |
| `auth.py` `get_status` | Include the `key` object. |
| `integration.py` `__init__` | Keep the existing copy into `CryptoManager` when load succeeded. |
| `print_service.py` `_decrypt_to_memfd` | Use the locked message when `key_state == "locked"`. |
| `ui/script.js` `renderStatus` | Render `key.message` and open the pairing drawer when `key.state === "locked"`. |

`server.add_warning()` is available on the Moonraker server object the component already holds. Mainsail displays those warnings on the machine page. A louder `moonraker.log` line is for support and does not replace the warning.

## Tests

- Decrypt fixture whose last byte is `0` returns `None` and does not raise.
- Decrypt fixture with a real PKCS7 pad still returns the key text.
- Load of an existing file that fails decrypt sets `locked`, does not call `_save_dlt_private_key_to_disk`, and does not replace the file bytes.
- `initialize()` on a locked key does not generate a key.
- `start_pairing()` on a locked key does generate, assigns `CryptoManager`, and clears `locked`.
- Status payload contains `key.state == "locked"` and the re-pair sentence.
- `_decrypt_to_memfd` failure message is the re-pair sentence when locked, and the existing sentence when the key was never loaded.

## Out of scope

- Changing the fingerprint inputs.
- Recovering a key file that was already overwritten.
- Website copy beyond the job `message` the plugin already sends.
