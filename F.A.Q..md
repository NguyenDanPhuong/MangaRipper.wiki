### Cannot download from MangaFox. It returns, "The remote server returned an error: (503) Server Unavailable"

MangaFox returns an error when an IP has made too many connections in a short amount of time. Please don't download from MangaFox while browsing it at the same time. Also, don't run more than 1 instance of MangaRipper to download from MangaFox.

### Cannot start MangaRipper. The log file shows nothing!

Windows blocks files downloaded from the Internet from running. The built-in unzip function in Windows keeps blocking all extracted files from a blocked zip file (some other programs do it too). 

To prevent this happened, use 7-Zip (7-zip.org) to extract files.

Or to unblock all files, please run PowerShell and execute following command: `Dir "<Path to MangaRipper folder>" -Recurse | Unblock-File`

### Cannot download from KissManga?

KissManga had encrypted link and required to decrypt with keys. To get the keys please do the following.

- Use Google Chrome browser. Open a KissManga page that shows the page image. Ex: http://kissmanga.com/Manga/Naruto/Naruto-Side-Story-001?id=290947
- Open Developer Tools by press F12 on Chrome. Open Console tab.
- Type chko then press enter to get chko.
- Type iv.toString() then press enter to get iv.
- Open MangaRipper.Configuration.json file in app directory then updates chko and iv in it.

### What's Add Prefix Counter?

When a manga has some difference chapters with the same name. You can use this feature to add the prefix to those chapters.

When a manga has some difference chapters with the same name. You can use this feature to add the prefix to those chapters.

### Download from Batoto with your personal account?

Open MangaRipper.Configuration with your text editor (notepad, etc) and change the default username and password with your username and password.
