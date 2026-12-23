# VYRO Studio

## Build the IPA
1. Create a GitHub repository and upload everything in this folder.
2. Check that `.github/workflows/ios.yml` is there. Web uploads often skip hidden folders. If it is missing, use **Add file > Create new file**, name it `.github/workflows/ios.yml`, and paste the contents.
3. Open **Actions > Build IPA > Run workflow**.
4. When it finishes, download **VYRO-Studio-ipa** from the run page and unzip it.

## Install on iPhone
The IPA is unsigned. Sign and install it with Sideloadly or AltStore using your Apple ID.
With a free Apple ID the app expires after 7 days and must be reinstalled.

## Known limits
- Color effects (brightness, contrast, saturation, hue, blur, sepia and similar) do not work in the iOS web view.
- Export records in real time. Keep the app open until it finishes.
- To save an export, choose "Save Video" in the share sheet.
