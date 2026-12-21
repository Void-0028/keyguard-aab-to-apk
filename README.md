# keyguard-aab-to-apk

GitHub Actions workflow that converts an Android App Bundle (`.aab`) artifact from [`AChep/keyguard-app`](https://github.com/AChep/keyguard-app) into an installable **universal `.apk`** using Google's [`bundletool`](https://github.com/google/bundletool) and publishes it to **Releases**.

## How to use

1. Go to the **Actions** tab → **Convert AAB to APK** → **Run workflow**.
2. Enter:
   - `repo`: `AChep/keyguard-app` (default)
   - `run_id`: The GitHub Actions run ID (e.g., `50672343073`), or leave blank to use the latest successful `New Internal Release` run.
   - `artifact_name`: `app-android-aab` (default) or `app-wearos-aab`.
3. Once the workflow finishes, download the signed universal `.apk` from the **Releases** page.

## Optional secrets (for consistent updates)

Without secrets, the workflow generates a temporary signing keystore on each run (which means you may need to uninstall the previous build before installing a newer one). To sign with a persistent keystore:

- `KEYSTORE_BASE64`: base64-encoded `.jks` keystore file
- `KEYSTORE_PASSWORD`: keystore password
- `KEY_ALIAS`: key alias
- `KEY_PASSWORD`: key password
- `GH_PAT` (optional): GitHub PAT if downloading artifacts from a repo that requires explicit token access
