### Cannot download from MangaFox. It returns "The remote server returned an error: (503) Server Unavailable"

MangaFox returns an error when an IP has made too many connections in a short amount of time. Please don't download and browsing MangaFox at the same time and don't run more than 1 instance of MangaRipper to download from MangaFox.

### Cannot start MangaRipper. The log file shows nothing!

Windows blocks file download from the internet from running. The built-in unzip function in Windows keeps blocking all extracted files from a blocked zip file (some other programs does it too).

To unblock all files please run PowerShell and execute following command: `Dir "<Path to MangaRipper folder>" -Recurse | Unblock-File`

