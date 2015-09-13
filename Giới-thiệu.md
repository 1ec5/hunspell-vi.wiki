Ngôn ngữ: [English](https://github.com/1ec5/hunspell-vi) | **Tiếng Việt**

# Bộ kiểm tra chính tả tiếng Việt

Chúng tôi đang phát triển các bộ kiểm tra chính tả tiếng Việt, dùng phần mềm kiểm tra chính tả [Hunspell](http://hunspell.sourceforge.net/).

## OpenOffice.org
[![OpenOffice.org](http://www.openoffice.org/branding/images/bannerlogo.png)](http://vi.openoffice.org/)

| Phiên bản 2 | Phiên bản 3 / LibreOffice |
|-------------|---------------------------|
| [hướng dẫn cài đặt](Cài đặt) | [phần mở rộng OXT](http://extensions.openoffice.org/en/project/Vietnamese_SpellChecker) |

## Firefox và Thunderbird

Các từ điển kiểm tra chính tả tiếng Việt cũng được gói vào phần mở rộng hợp với Firefox và Thunderbird, phiên bản 2.0 trở lên. Phần mở rộng cung cấp hai từ điển: một cái bỏ dấu kiểu mới (vd: _xoá_), còn cái kia bỏ dấu kiểu cũ (_xóa_).
  * [Cài đặt](https://addons.mozilla.org/vi/firefox/addon/vietnamese-dictionary/versions/?src=external-github-wiki) phiên bản mới nhất trong Firefox hoặc Thunderbird. Xin viết lời phê bình tại [trang của phần mở rộng](https://addons.mozilla.org/vi/firefox/addon/vietnamese-dictionary/?src=external-github-wiki).
  * Hoặc tải xuống mã nguồn mới nhất từ kho Subversion và tạo ra tập tin `vi_dictionary.xpi` để cài đặt trong Firefox hoặc Thunderbird:
```
git clone https://github.com/1ec5/hunspell-vi.git
cd hunspell-spellcheck-vi/firefox_thunderbird/
./build.sh
```

[Thêm chi tiết](http://notes.1ec5.org/archives/2008/06/05/dictionary.html) về phần mở rộng này, bao gồm hướng dẫn sử dụng.
