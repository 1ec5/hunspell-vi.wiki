Language: **English** | [Tiếng Việt](Giới thiệu)

# Vietnamese Spell Checker

We are developing a set of spell checking dictionaries for Vietnamese, based on the [Hunspell](http://hunspell.sourceforge.net/) spell checking engine.

## OpenOffice.org
[![OpenOffice.org](http://www.openoffice.org/branding/images/bannerlogo.png)](http://vi.openoffice.org/)

| Version 2 | Version 3 / Libreoffice |
|-----------|-------------------------|
| [installation instructions](Installation) | [OXT extension](http://extensions.openoffice.org/en/project/Vietnamese_SpellChecker) |

## Firefox and Thunderbird

The Vietnamese spell checking dictionaries have also been packaged into an extension for Firefox and Thunderbird, version 2.0 or above. The extension provides two dictionaries: one that prefers the new style of accent marks (e.g., _xoá_), and one that prefers the old style (_xóa_).
  * [Install](https://addons.mozilla.org/firefox/addon/vietnamese-dictionary/versions/?src=external-github-wiki) the latest release for Firefox or Thunderbird. Please write a review at [the extension's listing](https://addons.mozilla.org/firefox/addon/vietnamese-dictionary/?src=external-github-wiki).
  * Alternatively, grab the latest code from the Subversion repository and build the `vi_dictionary.xpi` file that you can install into Firefox or Thunderbird:
```
git clone https://github.com/1ec5/hunspell-vi.git
cd hunspell-spellcheck-vi/firefox_thunderbird/
./build.sh
```

[More information](http://notes.1ec5.org/archives/2008/06/05/dictionary.html) about this extension, including usage instructions.
