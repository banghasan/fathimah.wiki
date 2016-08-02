## AlQuran - Surat

Modul API berfungsi untuk mengakses dan mendapatkan daftar surat. 

Variasi info Surat : 

* Mendapatkan Seluruh Info Surat

   Format: `/quran/format/{tipe}/surat`

   **tipe** adalah `array` atau `json`

   Contoh: `http://api.fathimah.ga/quran/format/json/surat`


***


* Info Surat Tertentu

    Format: `/quran/format/{tipe}/surat/{nomorsurat}`

    **tipe** adalah `array` atau `json`

    **nomorsurat** antara 1 sampai dengan 114

   Contoh: `http://api.fathimah.ga/quran/format/json/surat/1`

***

* Info Surat Preformat
   