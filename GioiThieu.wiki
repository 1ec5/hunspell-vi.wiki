#summary Giới thiệu về dự án.
#labels Featured,Language-Vietnamese

|| Ngôn ngữ: [http://code.google.com/p/hunspell-spellcheck-vi/ English] | *Tiếng Việt* ||

=Bộ kiểm tra chính tả tiếng Việt=

Chúng tôi đang phát triển các bộ kiểm tra chính tả tiếng Việt, dùng phần mềm kiểm tra chính tả [http://hunspell.sourceforge.net/ Hunspell].

==!OpenOffice.org==
[http://vi.openoffice.org/ http://www.openoffice.org/branding/images/bannerlogo.png]

|| Phiên bản 2 || Phiên bản 3 / LibreOffice||
|| [installation_vi hướng dẫn cài đặt] || [http://extensions.openoffice.org/en/project/Vietnamese_SpellChecker phần mở rộng OXT] ||

== Firefox và Thunderbird ==

Các từ điển kiểm tra chính tả tiếng Việt cũng được gói vào phần mở rộng hợp với Firefox và Thunderbird, phiên bản 2.0 trở lên. Phần mở rộng cung cấp hai từ điển: một cái bỏ dấu kiểu mới (vd: _xoá_), còn cái kia bỏ dấu kiểu cũ (_xóa_).
  * [https://addons.mozilla.org/vi/firefox/addon/vietnamese-dictionary/versions/ Cài đặt] phiên bản mới nhất trong Firefox hoặc Thunderbird. Xin viết lời phê bình tại [https://addons.mozilla.org/vi/firefox/addon/vietnamese-dictionary/ trang của phần mở rộng].
  * Hoặc tải xuống mã nguồn mới nhất từ kho Subversion và tạo ra tập tin `vi_dictionary.xpi` để cài đặt trong Firefox hoặc Thunderbird:
{{{
svn co http://hunspell-spellcheck-vi.googlecode.com/svn/trunk/ hunspell-spellcheck-vi
cd firefox_thunderbird/
./build.sh
}}}

[http://notes.1ec5.org/archives/2008/06/05/dictionary.html Thêm chi tiết] về phần mở rộng này, bao gồm hướng dẫn sử dụng.