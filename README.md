# privacy-hash-checker-android
Android firefox that scans file hashes on virustotal. **No File Upload**

## Features
- Let's you search the filehash on virustotal. And prevent uploading in case the file is not in their database. (saves bandwidth)


<p float="left">
  <img
    src="[https://addons.mozilla.org/user-media/previews/thumbs/372/372080.jpg?modified=1778611330](https://github.com/user-attachments/assets/a41acf86-20ba-41b6-9d05-63103f2d065e)"
    height="auto"
  />
  <img
    src="[https://addons.mozilla.org/user-media/previews/thumbs/372/372081.jpg?modified=1778611330](https://github.com/user-attachments/assets/f0a69c68-1da8-4118-8752-1dfd17ce9034)"
    height="auto"
  />
</p>

## Download & Install

<a href="https://addons.mozilla.org/en-US/firefox/addon/privacy-hash-checker-android/"><img src="https://blog.mozilla.org/addons/files/2020/04/get-the-addon-fx-apr-2020.svg" alt='Get the Extension on Firefox' height="75"></a>

<!--
<a href="https://chrome.google.com/webstore/detail/i-still-dont-care-about-c/edibdbjcniadpccecjdfdjjppcpchdlm"><img src="https://developer.chrome.com/static/docs/webstore/branding/image/HRs9MPufa1J1h5glNhut.png" alt="Get the Extension on Chrome" height="75" style="border: 1px solid transparent; border-radius:6px;"></a>
-->


## Local Install:

## Android [Firefox]

- Download the .xpi from the [Releases](https://github.com/alphaxleonidas/privacy-hash-checker-android/releases) section.

- Enable debug menu:
  
  Open Firefox > Settings > About Firefox. Click on the Firefox logo 5 times > Enables Debug menu. 

- Disable signatures for extensions:[only needed if the file is unsigned]

  Go to a new tab. Type this in the URL: `about:config`. 

  Search `xpinstall.signatures.required` and toggle it to false. 

- Permananently Reveal Debug Menu:

  Go to settings page. Scroll down to `Secret Settings`. Enable `Keep Debug Menu revealed`.

- Install Extension:

  Go back to settings page. Scroll down and select `Install Extension from file`. Select `privacy-hash-checker-android.xpi`. 

- Now the extension should work permanently.

# Link Scanning as a Search Engine

  To scan a link via search bar, add this to your browser's search engine in browser settings:

  ```
https://www.virustotal.com/gui/search?query=%s
```
Now you can scan the link using virustotal as a search engine. 

# Issues
- Auto check downloaded files does not work on Android.
- Even a new tab is not opened unless the extension is clicked manually in Three dots > Extensions > Privacy Hash Checker

# Rough Work

[test](https://www.github.com/alphaxleonidas)
