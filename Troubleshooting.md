# Troubleshooting

## No snapshots are being created
- Confirm `snapshots.on-death`, `snapshots.on-join`, and `snapshots.on-quit` are enabled.
- Check that the player does not have `invsafe.bypass`.

## Restore did not apply for an offline player
- The restore is queued and applies on the player's next join.

## IO errors or missing files
- Verify permissions on `plugins/InvSafe/data/`.
- Check disk space and file system health.

## Diff output is empty or unexpected
- Ensure you selected the correct snapshot indices.
- Try `--nbt` if metadata changes are not shown.
