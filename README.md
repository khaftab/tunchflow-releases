# tunchflow-releases

1. First build the app (npm run tauri build) [Make sure password and secret key is avialble in the terminal].
2. Then create a new realease on github with correct tagging (version).
3. Then grab the downloadable link of the realase .exe file and update it in the URL of latest.json
4. Also, go to `E:\desktop-app\tauri-app\src-tauri\target\release\bundle\nsis` and copy the sig value and update it into latest.json.
5. Note that, this latest.json file is being fetched by the app to check for update and the update version will be grabbed from the URL that we have in the json file.
