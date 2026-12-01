# owasp-juice-shop-open-redirect

Temuan kerentanan Open Redirect pada parameter pengalihan, catatan rekognisi, penilaian dampak, remediasi, dan referensi OWASP Top 10 pada OWASP Juice Shop ([http://172.17.0.1:3000](http://172.17.0.1:3000)) menggunakan Firefox, curl, dan Burp Suite Professional.

Deskripsi
Open Redirect (Unvalidated Redirects and Forwards) adalah kerentanan keamanan aplikasi web yang terjadi ketika aplikasi menerima URL tujuan yang dikendalikan pengguna melalui parameter permintaan dan mengarahkan peramban atau klien ke URL tersebut tanpa validasi daftar tujuan yang aman. Kerentanan ini memungkinkan penyerang menyusun tautan yang tampak berasal dari domain atau aplikasi target untuk mengarahkan korban ke situs eksternal berbahaya.

Ringkasan Temuan

* Jenis Kerentanan: Open Redirect (Unvalidated Redirects and Forwards)
* Aplikasi Target: OWASP Juice Shop ([http://172.17.0.1:3000](http://172.17.0.1:3000))
* Rute dan Parameter Terdampak: /redirect?to=
* Payload Bukti Konsep: [https://github.com/tuasikal?pwned=https://github.com/juice-shop/juice-shop](https://www.google.com/search?q=https://github.com/tuasikal%3Fpwned%3Dhttps://github.com/juice-shop/juice-shop)
* Perilaku yang Diamati: Permintaan GET ke jalur /redirect dengan parameter to mengembalikan status HTTP 302 Found beserta header Location yang mengarah langsung ke URL tujuan eksternal yang diberikan pada parameter, sehingga peramban dialihkan ke halaman tujuan tersebut.

Catatan Teknis dan Rekognisi

* Analisis Pengalihan HTTP 302: Pengujian melalui Repeater Burp Suite Pro dan perintah curl -I terhadap [http://172.17.0.1:3000/redirect?to=https://github.com/tuasikal?pwned=https://github.com/juice-shop/juice-shop](https://www.google.com/search?q=http://172.17.0.1:3000/redirect%3Fto%3Dhttps://github.com/tuasikal%3Fpwned%3Dhttps://github.com/juice-shop/juice-shop) mengembalikan respons HTTP/1.1 302 Found dengan header Location yang memuat nilai parameter to tanpa pembatasan domain tujuan.
* Header Respons Aplikasi: Respons dari target menyertakan header seperti Access-Control-Allow-Origin: *, X-Content-Type-Options: nosniff, X-Frame-Options: SAMEORIGIN, dan X-Recruiting: /#/jobs.
* Validasi Pengalihan di Peramban: Saat tautan pengujian dibuka pada Firefox, peramban mengikuti pengalihan dan memuat halaman tujuan eksternal sesuai parameter to.
* Catatan Keamanan Dokumentasi: Seluruh pengujian dilakukan pada lingkungan lab lokal OWASP Juice Shop untuk keperluan pembelajaran dan dokumentasi portofolio teknis.

Dampak

* Risiko Phishing dan Rekayasa Sosial: Penyerang dapat memanfaatkan asal aplikasi target untuk menyamarkan tautan pengalihan ke situs eksternal yang meniru halaman masuk atau layanan tertentu guna mengecoh pengguna.
* Penyesatan Tujuan Navigasi: Pengguna yang mengklik tautan dengan parameter to yang dimodifikasi dapat diarahkan ke lokasi eksternal di luar kendali aplikasi tanpa validasi tujuan sebelumnya.
* Peningkatan Efektivitas Serangan Berantai: Open redirect dapat dikombinasikan dengan vektor lain dalam skenario rekayasa sosial untuk meningkatkan kepercayaan korban terhadap tautan yang dibagikan.


Log Bukti

* Screenshot_2026-12-01_05_52_25.png: Tampilan awal halaman utama OWASP Juice Shop pada [http://172.17.0.1:3000](http://172.17.0.1:3000) di peramban.
* Screenshot_2026-12-01_05_52_30.png: Intersepsi permintaan GET / terhadap [http://172.17.0.1:3000](http://172.17.0.1:3000) pada tab Proxy Burp Suite Pro.
* Screenshot_2026-12-01_05_53_03.png: Pengujian permintaan GET / di Repeater Burp Suite Pro yang mengembalikan respons HTTP 200 OK beserta dokumen HTML dan header respons.
* Screenshot_2026-12-01_05_53_36.png: Pengujian permintaan GET /redirect?to=[https://github.com/tuasikal?pwned=https://github.com/juice-shop/juice-shop](https://www.google.com/search?q=https://github.com/tuasikal%3Fpwned%3Dhttps://github.com/juice-shop/juice-shop) di Repeater Burp Suite Pro yang menghasilkan respons HTTP/1.1 302 Found dan header Location sesuai input.
* Screenshot_2026-12-01_05_53_50.png: Verifikasi header respons melalui terminal Kali Linux menggunakan curl -I yang menampilkan status HTTP/1.1 302 Found dan header Location mengarah ke URL tujuan.
* Screenshot_2026-12-01_05_54_02.png: Tampilan peramban yang telah dialihkan ke [https://github.com/tuasikal?pwned=https://github.com/juice-shop/juice-shop](https://www.google.com/search?q=https://github.com/tuasikal%3Fpwned%3Dhttps://github.com/juice-shop/juice-shop).

Referensi

* Status CVE: Tidak Berlaku (Tidak ada ID CVE yang ditetapkan karena OWASP Juice Shop adalah aplikasi pelatihan yang sengaja dibuat rentan, sehingga temuan dipetakan ke klasifikasi kerentanan standar dibandingkan CVE perangkat lunak tertentu)
* OWASP Unvalidated Redirects and Forwards Cheat Sheet: [https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html)
* CWE-601: URL Redirection to Untrusted Site (Open Redirect)
* OWASP Top 10:2021 - A01:2021 Broken Access Control ([https://owasp.org/Top10/A01_2021-Broken_Access_Control/](https://owasp.org/Top10/A01_2021-Broken_Access_Control/))
* Dokumentasi OWASP Juice Shop: [https://pwning.owasp-juice.shop/](https://pwning.owasp-juice.shop/)

