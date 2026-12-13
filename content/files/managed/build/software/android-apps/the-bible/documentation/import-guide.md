# Bible import guide

The Bible can read the included World English Bible offline, and you can import other translations as local files.

## Import a translation

1. Open **Settings → Manage Bibles → Import Bible**, or choose **Import my Bible** during onboarding.
2. Select a scripture file on your device. If your download is a ZIP archive, extract the scripture file first.
3. Review the title, abbreviation, language, canon, and any warnings. Install the translation for offline reading.

You can switch translations from the Bible page or the reader. A partial Bible can be installed if its supplied structure is valid. Review the book, chapter, and verse counts if you expect a complete edition.

| Format | Files |
| --- | --- |
| The Bible JSON | `.json` |
| USFM | `.usfm`, `.sfm` |
| USX | `.usx` |
| Zefania XML | `.xml` |
| thiagobodruk Bible | `.json`, `.xml` |

The importer accepts individual UTF-8 files up to 64 MiB. It does not merge ZIP archives or separate books into one translation. Only import or share files you have permission to use. The [file format reference](https://github.com/Stephenpaul-03/The-Bible/blob/main/docs/bible-format.md) provides schema details and format-specific limitations.
