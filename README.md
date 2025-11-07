# scrcpy-packaging

Automated Debian packaging and PPA upload for scrcpy and scrcpy-server.

## Overview
This repository contains:
- Upstream source trees for `scrcpy` (client) and `scrcpy-server` (prebuilt server binary)
- Debian packaging (`debian/` directories) for both client and server
- GitHub Actions workflow for automated build and upload to Launchpad PPA

## Features
- Automatically builds and signs source packages for both client and server
- Uploads to Launchpad PPA (`ppa:ihskas/scrcpy`)
- Auto-increments the PPA version suffix to avoid duplicate uploads
- Handles password-protected GPG keys for signing
- Keeps build artifacts and secrets out of git via `.gitignore`

## Usage
1. **Set up GitHub Secrets:**
   - `PPA_GPG_KEY`: Your ASCII-armored private GPG key
   - `DPUT_CONFIG`: Your `~/.dput.cf` config
   - `PPA_GPG_PASSPHRASE`: Your GPG key passphrase
2. **Push your changes to GitHub.**
3. **Run the workflow:**
   - Go to GitHub Actions → "Build and Upload to PPA"
   - Enter the desired `scrcpy_version` (e.g., `v3.3.3`) and `ppa_target` (e.g., `noble`)
   - The workflow will build, sign, and upload both packages, auto-incrementing the version suffix as needed

## Directory Structure
```
scrcpy-packaging/
├── scrcpy/            # Client source + debian packaging
├── scrcpy-server/     # Prebuilt server binary + debian packaging
├── .github/workflows/ # CI workflow
├── .gitignore         # Ignore build artifacts and secrets
├── README.md          # This file
```

## Troubleshooting
- If Launchpad rejects a build due to duplicate version, simply re-run the workflow; it will auto-increment the suffix.
- For GPG or dput errors, verify your secrets are set correctly and match your local config.

## License
See upstream LICENSE files in `scrcpy/` and `scrcpy-server/`.

Maintained by IshuSinghSE <ishu.111636@yahoo.com>  and contributors.

## References & Appreciation
- This packaging is based on the outstanding work of [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy).
- All credit for the core project, Android server, and client code goes to the original authors and contributors.
- If you use or benefit from this packaging, please star and support the upstream repo!

