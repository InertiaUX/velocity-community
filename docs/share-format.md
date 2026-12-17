# Community share format

A public GitHub Release is a Community listing when it contains `velocity-community.json` and the files named in that manifest.

Keep `github-release.txt` off the release. It is the local upload checklist.

## Manifest

```json
{
  "format": "velocity-community",
  "version": 1,
  "titleId": "PPSA00000",
  "titleName": "Game title",
  "saveName": "save-folder",
  "description": "100% Platinum",
  "package": "archive",
  "files": [
    { "name": "save.zip", "sha256": "...", "size": 1234 }
  ]
}
```

- `format` is `velocity-community`
- `package` is `archive` when the save fits in one `save.zip`, or `files` when GitHub's file limit needs the save split
- `sha256` is the lowercase hex digest of each uploaded file
- If Velocity does not find a PPSA, `titleName` is the game title the uploader typed so Community search can find it

A GitHub Release file stays under 2 GiB. Larger saves keep each file, and split any file that is itself over the limit.

Before a save can be packed for upload, Velocity copies it and removes ACCOUNT_ID from that copy. The original save stays local. Encrypted saves need to be decrypted first.
