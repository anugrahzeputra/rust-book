# The Rust Programming Language

![Build Status](https://github.com/rust-lang/book/workflows/CI/badge.svg)

Repositori ini berisi kode sumber dari buku "The Rust Programming Language".

[Buku ini tersedia dalam bentuk fisik dari No Starch Press][nostarch].

[nostarch]: https://nostarch.com/rust-programming-language-3e

Kita juga bisa membaca buku ini secara gratis online. Silakan lihat buku yang disertakan dengan rilis Rust [stable], [beta], atau [nightly] terbaru. Perlu diketahui bahwa masalah pada versi-versi tersebut mungkin sudah diperbaiki di repositori ini, karena rilis-rilis tersebut jarang diperbarui.

[stable]: https://doc.rust-lang.org/stable/book/
[beta]: https://doc.rust-lang.org/beta/book/
[nightly]: https://doc.rust-lang.org/nightly/book/

Lihat bagian [releases] untuk mengunduh kode dari semua daftar kode yang muncul di buku ini.

[releases]: https://github.com/rust-lang/book/releases

## Status Pengembangan

Sejak edisi cetak ke-3 *The Rust Programming Language*, kami menganggap buku ini sudah lengkap dalam mencakup topik-topik penting Rust. Berkat jaminan kompatibilitas ke belakang (*backwards compatibility*) Rust, semua contoh kode dalam buku yang dapat dikompilasi akan tetap bisa dikompilasi selama `Cargo.toml` kita mencantumkan `edition = "2024"`.

Oleh karena itu, saat ini kami menjeda penerimaan *issue* dan *pull request* baru. [Seperti halnya Donald Knuth](https://www-cs-faculty.stanford.edu/~knuth/moratorium.html), kami menerima lonjakan laporan dan membutuhkan waktu untuk mengejar ketertinggalan secara bertahap.

Semua *issue* atau *pull request* yang diajukan akan ditutup otomatis, kecuali akun pengirimnya berada di organisasi GitHub `rust-lang` atau *issue* tersebut ditujukan untuk terjemahan. *Issue* untuk terjemahan buku dikecualikan agar para penerjemah dapat terus saling menemukan satu sama lain.

Jika Rust membuat perubahan atau penambahan besar, kami akan mengevaluasi kembali jeda ini pada saat itu. Kami akan tetap memperbarui output compiler pada edisi *online* buku ini di setiap rilis stabil Rust.

## Persyaratan

Membangun buku ini membutuhkan [mdBook], idealnya versi yang sama dengan yang digunakan rust-lang/rust di [file ini][rust-mdbook]. Cara mendapatkannya:

[mdBook]: https://github.com/rust-lang/mdBook
[rust-mdbook]: https://github.com/rust-lang/rust/blob/HEAD/src/tools/rustbook/Cargo.toml

```bash
$ cargo install mdbook --locked --version <version_num>
```

Buku ini juga menggunakan dua plugin mdbook yang merupakan bagian dari repositori ini. Jika kita tidak menginstalnya, kita akan melihat peringatan saat membangun dan outputnya tidak akan terlihat benar, tetapi kita tetap bisa membangun bukunya. Untuk menggunakan plugin tersebut, jalankan:

```bash
$ cargo install --locked --path packages/mdbook-trpl --force
```

## Membangun

Untuk membangun buku, ketik:

```bash
$ mdbook build
```

Outputnya akan berada di subdirektori `book`. Untuk melihatnya, buka di browser web kita.

_Firefox:_

```bash
$ firefox book/index.html                       # Linux
$ open -a "Firefox" book/index.html             # OS X
$ Start-Process "firefox.exe" .\book\index.html # Windows (PowerShell)
$ start firefox.exe .\book\index.html           # Windows (Cmd)
```

_Chrome:_

```bash
$ google-chrome book/index.html                 # Linux
$ open -a "Google Chrome" book/index.html       # OS X
$ Start-Process "chrome.exe" .\book\index.html  # Windows (PowerShell)
$ start chrome.exe .\book\index.html            # Windows (Cmd)
```

Untuk menjalankan tes:

```bash
$ cd packages/trpl
$ mdbook test --library-path packages/trpl/target/debug/deps
```

### Terjemahan

Kami sangat senang jika ada yang membantu menerjemahkan buku ini! Lihat label [Translations] untuk bergabung dalam upaya yang sedang berjalan. Buka issue baru untuk mulai mengerjakan bahasa baru! Kami sedang menunggu [dukungan mdbook] untuk banyak bahasa sebelum menggabungkannya, tapi silakan mulai saja!

[Translations]: https://github.com/rust-lang/book/issues?q=is%3Aopen+is%3Aissue+label%3ATranslations
[mdbook support]: https://github.com/rust-lang/mdBook/issues/5

## Pengecekan Ejaan

Untuk memindai file sumber dari kesalahan ejaan, kita bisa memakai skrip `spellcheck.sh` di direktori `ci`. Skrip ini butuh kamus kata valid di `ci/dictionary.txt`. Jika skripnya salah mendeteksi kata yang benar sebagai salah (false positive), tambahkan kata tersebut ke `ci/dictionary.txt` (tetap jaga urutan abjad untuk konsistensi).
