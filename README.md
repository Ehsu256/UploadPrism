# UploadPrism
Browser extension for uploading images and videos from the internet to your PhotoPrism library via context menu.

## AI usage

The popup UI was made with the help of AI (Github Copilot on its free version). Everything else was coded by hand.

## How to install
1. Go to [releases](https://github.com/Ehsu256/UploadPrism/releases)
2. Download the .rar or .zip file from the latest release
3. Decompress the downloaded file (you should get folder with various files inside it)
4. In your browser, go to "Manage extensions" menu and enable "Developer mode"
5. Click on the "Load unpacked" that appears after the previous step
6. Select the folder named "extension" from the decompressed file

Alternatively you can clone the repository and load the "extension" folder (which could have more features and changes than the release version), however this comes with a higher risk of having an unstable version with bugs or that may not even work.

## How to use
1. Click on the extension icon
2. Fill the form with the URL of your PhotoPrism instance and an authentication token - [how to get authentication token](https://docs.photoprism.app/user-guide/settings/account/#apps-and-devices)
3. Click the "Connect" button <br>
<img height="300" alt="interface_v3-alpha" src="https://github.com/user-attachments/assets/b4bb6543-a85f-4d39-850a-1b50c0a38e69" /> <br>
4. Right-click an internet image or video, a button that says "Upload to PhotoPrism" should appear
    - Note that some websites will not allow this button to appear and thus you can't upload the media. There is currently a WIP feature to tackle this for some websites once it's added
5. Click on the "Upload to PhotoPrism" button and the image/video should appear in your library after a few seconds <br>
<img width="300" alt="image" src="https://github.com/user-attachments/assets/5d36b645-a632-43f2-87ab-0c39eb7e1a3c" />
