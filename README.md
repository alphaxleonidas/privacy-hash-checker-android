# privacy-hash-checker-android
Android firefox that scans file hashes on virustotal. **No File Upload**



## Android [Firefox]

- Clone the Android repo:

```
git clone https://www.github.com/alphaxleonidas/privacy-hash-checker-android.git
```
  Or just download the .xpi from the [Releases](https://github.com/alphaxleonidas/privacy-hash-checker-android/releases) section.

- Enable debug menu:
  
  Open Firefox > Settings > About Firefox. Click on the Firefox logo 5 times > Enables Debug menu. 

- Disable signatures for extensions:

  Go to a new tab. Type this in the URL: `about:config`. 

  Search `xpinstall.signatures.required` and toggle it to false. 

- Permananently Reveal Debug Menu:

  Go to settings page. Scroll down to `Secret Settings`. Enable `Keep Debug Menu revealed`.

- Install Extension:

  Go back to settings page. Scroll down and select `Install Extension from file`. Select `privacy-hash-checker-android.xpi`. 

Now the extension should work permanently.

# Link Scanning as a Search Engine

  To scan a link via virustotal on the search bar, add this to the list of search engine to your browser: (if on pc, you can create a keyword/shortcut e.g. "v") 

  ```
https://www.virustotal.com/gui/search?query=%s
```
Now you can scan the link using virustotal as a search engine. 

# Rough Work

[hidden](https://www.virustotal.com/gui/search?query=https%3A%2F%2Fhttps://www.deviantart.com%2Fmaciedevis%2Fcommission%2FFULL-BODY-1713765)

[test](https://www.github.com/alphaxleonidas)
