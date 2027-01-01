# Sync

Steel Screen works with no account. Sync copies your data between devices through a provider you choose.

## Providers

| Provider | Status | Notes |
|---|---|---|
| None | Default | One device; JSON export is the backup |
| Steel Screen Server | First | Self-hosted; also serves the web app |
| iCloud (CloudKit) | Deferred | Assumed to need paid Apple membership |
| WebDAV folder | Possible later | Encrypted operation files, no live updates |

Jellyfin's own watched state is separate. It syncs with its source, not as an account.

If iCloud is added later, note that web sign-in sessions last 30 minutes, or two weeks with "Keep me signed in". Developers also report private data being unavailable on the web with Advanced Data Protection enabled.

## Exchange

1. A change writes its [register](data-model.md#registers) locally and marks it dirty.
2. Push sends dirty registers. Repeats are harmless.
3. Pull requests everything changed after the last cursor.
4. Merge applies newer values and updates derived tables.
5. An open connection signals new data, which triggers a pull. Missing a signal is harmless.

Sync at launch, on returning to the foreground, after changes (two-second delay), and every 15 minutes while active. Failures back off up to 15 minutes. iOS background execution is not guaranteed, so correctness never depends on it.

The protocol, storage and sign-in design are in [Framework](framework.md#part-4-accounts).

## Merge rules

| Data | Rule |
|---|---|
| Ratings, preferences, source fields | Latest clock wins, per field |
| Watchlist, followed teams and leagues | Latest add or remove wins |
| Notes | Latest save wins as a whole; the losing version is kept locally for 30 days |
| Playback | Sessions merge by ID; latest update wins inside one |
| Resume position | From the most recently updated session, **not** the furthest position |
| Watched | Explicit marks and completions are ordered by clock; latest wins |
| Play count | Number of distinct completed sessions |
| Caption repair | Latest wins per fingerprint and subtitle |
| Source deletion | Final; credentials are removed too |

Equal clocks fall back to device ID. Deletion markers are kept permanently, since they are tiny, so a device can return after any length of time.

Using the most recent position matters for rewatching: starting again must not jump to the end.

## Credentials

- Each device keeps tokens in Keychain, available after first unlock.
- By default, sources sync without secrets and each device signs in once.
- Optional **secret sync** encrypts tokens before upload. The key comes from a passphrase the server never receives, derived with Argon2id. Secrets use XChaCha20-Poly1305.
- A forgotten passphrase cannot be recovered. Reset it and sign in to sources again.

Watch history and notes are readable by the server, which the web app depends on. The server is assumed to be yours.

## Account actions

Sign in, list devices, revoke a device, export data, move to another provider, and delete all server data. Signing out asks whether to keep or erase the local copy.
