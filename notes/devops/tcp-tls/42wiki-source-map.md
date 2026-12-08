# 42Wiki: TCP va TLS manbalari xaritasi

Tekshirildi: 2026-12-08. 42Wiki qidiruv API’si (/api/search) va maqolalar grafigi (/api/graph) orqali TCP/TLS mavzusiga bevosita bog‘liq sahifalar qidirildi. Bu fayl — manbalar xaritasi; darsning o‘zi emas.

## Tavsiya etilgan o‘qish tartibi

### 1. Tarmoq va TCP poydevori

- [TCP/IP](https://wiki.42.uz/TCP-IP.md) — to‘rt qatlam va encapsulation.
- [IP](https://wiki.42.uz/IP.md), [DNS](https://wiki.42.uz/DNS.md), [Port](https://wiki.42.uz/Port.md), [Socket](https://wiki.42.uz/Socket.md) — manzilni topish va endpoint tushunchalari.
- [TCP](https://wiki.42.uz/TCP.md), [SYN](https://wiki.42.uz/SYN.md), [ACK](https://wiki.42.uz/ACK.md) — ulanish ochish, ma’lumot oqimi va yopish.
- [UDP](https://wiki.42.uz/UDP.md) — TCP bilan taqqoslash uchun.

### 2. HTTPS va TLS

- [HTTPS](https://wiki.42.uz/HTTPS.md) — HTTP ma’lumotlari TLS bilan himoyalanishi.
- [TLS](https://wiki.42.uz/TLS.md) — maxfiylik, yaxlitlik, autentifikatsiya va umumiy handshake ko‘rinishi.
- [TLS Handshake](https://wiki.42.uz/TLS-Handshake.md) — juda qisqa atama sahifasi.
- [TLS 1.3](https://wiki.42.uz/TLS-1-3.md) — 1-RTT, 0-RTT va TLS 1.2 bilan taqqoslash.
- [SSL](https://wiki.42.uz/SSL.md), [mTLS](https://wiki.42.uz/mTLS.md), [SNI](https://wiki.42.uz/SNI.md) — tarixiy nom, client sertifikati va server nomini ko‘rsatish.

### 3. Sertifikatlar va kalit almashish

- [X.509 Certificate](https://wiki.42.uz/X509-Certificate.md), [Certificate](https://wiki.42.uz/Certificate.md), [Certificate Authority](https://wiki.42.uz/Certificate-Authority.md), [PKI](https://wiki.42.uz/PKI.md) — sertifikat, CA va ishonch zanjiri.
- [Diffie–Hellman](https://wiki.42.uz/Diffie-Hellman.md), [ECC](https://wiki.42.uz/ECC-Elliptic-Curve.md), [Perfect Forward Secrecy](https://wiki.42.uz/Perfect-Forward-Secrecy.md) — umumiy sir va sessiyalar orasidagi himoya.
- [Cryptography](https://wiki.42.uz/Cryptography.md), [Encryption](https://wiki.42.uz/Encryption.md), [HMAC](https://wiki.42.uz/HMAC.md), [AES-GCM](https://wiki.42.uz/AES-GCM.md) — ochiq kalitli va simmetrik kriptografiya, autentifikatsiyalangan shifrlash.
- [RSA](https://wiki.42.uz/RSA.md), [Key-Derivation-Function](https://wiki.42.uz/Key-Derivation-Function.md), [SHA](https://wiki.42.uz/SHA.md), [ChaCha20](https://wiki.42.uz/ChaCha20.md), [AEAD](https://wiki.42.uz/AEAD.md), [CSR](https://wiki.42.uz/CSR-Certificate-Signing-Request.md) — handshake’dagi imzo, hash, kalit hosil qilish va boshqa algoritmlar uchun qo‘shimcha manbalar.

### 4. HTTP transporti va amaliy kuzatuv

- [QUIC](https://wiki.42.uz/QUIC.md), [HTTP/2](https://wiki.42.uz/HTTP-2.md), [HTTP/3](https://wiki.42.uz/HTTP-3.md) — HTTPS har doim TCP ustida bo‘lmasligini tushunish.
- [curl](https://wiki.42.uz/curl.md), [Wireshark](https://wiki.42.uz/Wireshark.md), [tcpdump](https://wiki.42.uz/tcpdump.md) — ulanish va handshake’ni kuzatish vositalari.
- [Network Sniffing](https://wiki.42.uz/Network-Sniffing.md), [Network Analysis](https://wiki.42.uz/Network-Analysis.md), [Timeout](https://wiki.42.uz/Timeout.md), [netstat](https://wiki.42.uz/netstat.md), [lsof](https://wiki.42.uz/lsof.md) — trafikni ko‘rish va TCP muammolarini tashxislash.
- [MITM](https://wiki.42.uz/MITM.md), [SSL Strip](https://wiki.42.uz/SSL-Strip.md), [HSTS](https://wiki.42.uz/HSTS.md), [SSL Certificate](https://wiki.42.uz/SSL-Certificate.md), [Let’s Encrypt](https://wiki.42.uz/Lets-Encrypt.md) — HTTPS himoyasi, sertifikat olish va noto‘g‘ri konfiguratsiya xavflari.

## Qidiruvda alohida maqola topilmagan mavzular

42Wiki qidiruv indeksida TCP retransmission, flow/congestion control, TIME_WAIT va TLS record layer uchun alohida, chuqur sahifalar topilmadi. TLS Handshake sahifasi ham qisqa atama izohi. Bu mavzularni standart RFC’lardan o‘rganamiz; 42Wiki’dagi bog‘liq umumiy sahifalar esa kirish va qo‘shimcha kontekst beradi.

## Wiki sahifalarini to‘g‘ri talqin qilish

42Wiki’dagi TCP maqolasi handshake’ni SYN → SYN-ACK → ACK deb ko‘rsatadi; bu kirish uchun foydali. Ammo segment/paket, byte stream va TCP’ning oqim boshqaruvi bilan congestion control’i batafsil ajratilmagan. UDP ham o‘z-o‘zidan “tezroq” degani emas; ilovaga reliability’ni o‘zi boshqarish imkonini beradi.

42Wiki TLS/TLS 1.3 sahifalari foydali umumiy tasvir beradi, lekin TLS 1.3’ning aniq xabarlar tartibi uchun yetarli emas. Odatda ClientHello va ServerHello’da key_share kelishiladi; so‘ng server EncryptedExtensions, (ixtiyoriy CertificateRequest), Certificate, CertificateVerify va Finished yuboradi. Client sertifikatni tekshirib, o‘z Finished’ini yuboradi.

TLS 1.3 haqida ikki muhim tuzatish:

- RFC 9846 (2026) RFC 8446’ni almashtirgan, versiya raqami 1.3 bo‘lib qolgan; shuning uchun 2018-yildagi matn hozirgi so‘nggi matn emas.
- “TLS 1.3 faqat (EC)DHE qiladi va har doim forward secrecy beradi” degan umumlashma eskirgan: hozirgi standart KEM asosidagi almashuvni ham qamraydi; PSK-only rejimida application data uchun forward secrecy bo‘lmasligi mumkin.

TCP handshake, sequence raqamlari va SYN’ning bitta raqam joy egallashi bo‘yicha aniqlashtirish uchun [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293.html); TLS 1.3’ning joriy qoidalari va xabarlari uchun [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846.html) asos qilib olinadi. 42Wiki’dagi sodda misollar konsepsiyani o‘rgatadi; RFC esa aniq standart.
