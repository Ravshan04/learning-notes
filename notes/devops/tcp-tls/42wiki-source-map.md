# 42Wiki: TCP va TLS manbalari xaritasi

Tekshirildi: 2026-12-08. 42Wiki qidiruv API’si (/api/search) va maqolalar grafigi (/api/graph) orqali TCP/TLS mavzusiga bevosita bog‘liq sahifalar qidirildi. Bu fayl — manbalar xaritasi; darsning o‘zi emas.

## Tavsiya etilgan o‘qish tartibi

### 1. Tarmoq va TCP poydevori

- [TCP/IP](https://wiki.42.uz/api/page/TCP-IP) — to‘rt qatlam va encapsulation.
- [IP](https://wiki.42.uz/api/page/IP), [DNS](https://wiki.42.uz/api/page/DNS), [Port](https://wiki.42.uz/api/page/Port), [Socket](https://wiki.42.uz/api/page/Socket) — manzilni topish va endpoint tushunchalari.
- [TCP](https://wiki.42.uz/api/page/TCP), [SYN](https://wiki.42.uz/api/page/SYN), [ACK](https://wiki.42.uz/api/page/ACK) — ulanish ochish, ma’lumot oqimi va yopish.
- [UDP](https://wiki.42.uz/api/page/UDP) — TCP bilan taqqoslash uchun.

### 2. HTTPS va TLS

- [HTTPS](https://wiki.42.uz/api/page/HTTPS) — HTTP ma’lumotlari TLS bilan himoyalanishi.
- [TLS](https://wiki.42.uz/api/page/TLS) — maxfiylik, yaxlitlik, autentifikatsiya va umumiy handshake ko‘rinishi.
- [TLS Handshake](https://wiki.42.uz/api/page/TLS-Handshake) — juda qisqa atama sahifasi.
- [TLS 1.3](https://wiki.42.uz/api/page/TLS-1-3) — 1-RTT, 0-RTT va TLS 1.2 bilan taqqoslash.
- [SSL](https://wiki.42.uz/api/page/SSL), [mTLS](https://wiki.42.uz/api/page/mTLS), [SNI](https://wiki.42.uz/api/page/SNI) — tarixiy nom, client sertifikati va server nomini ko‘rsatish.

### 3. Sertifikatlar va kalit almashish

- [X.509 Certificate](https://wiki.42.uz/api/page/X509-Certificate), [Certificate](https://wiki.42.uz/api/page/Certificate), [Certificate Authority](https://wiki.42.uz/api/page/Certificate-Authority), [PKI](https://wiki.42.uz/api/page/PKI) — sertifikat, CA va ishonch zanjiri.
- [Diffie–Hellman](https://wiki.42.uz/api/page/Diffie-Hellman), [ECC](https://wiki.42.uz/api/page/ECC-Elliptic-Curve), [Perfect Forward Secrecy](https://wiki.42.uz/api/page/Perfect-Forward-Secrecy) — umumiy sir va sessiyalar orasidagi himoya.
- [Cryptography](https://wiki.42.uz/api/page/Cryptography), [Encryption](https://wiki.42.uz/api/page/Encryption), [HMAC](https://wiki.42.uz/api/page/HMAC), [AES-GCM](https://wiki.42.uz/api/page/AES-GCM) — ochiq kalitli va simmetrik kriptografiya, autentifikatsiyalangan shifrlash.
- [RSA](https://wiki.42.uz/api/page/RSA), [Key-Derivation-Function](https://wiki.42.uz/api/page/Key-Derivation-Function), [SHA](https://wiki.42.uz/api/page/SHA), [ChaCha20](https://wiki.42.uz/api/page/ChaCha20), [AEAD](https://wiki.42.uz/api/page/AEAD), [CSR](https://wiki.42.uz/api/page/CSR-Certificate-Signing-Request) — handshake’dagi imzo, hash, kalit hosil qilish va boshqa algoritmlar uchun qo‘shimcha manbalar.

### 4. HTTP transporti va amaliy kuzatuv

- [QUIC](https://wiki.42.uz/api/page/QUIC), [HTTP/2](https://wiki.42.uz/api/page/HTTP-2), [HTTP/3](https://wiki.42.uz/api/page/HTTP-3) — HTTPS har doim TCP ustida bo‘lmasligini tushunish.
- [curl](https://wiki.42.uz/api/page/curl), [Wireshark](https://wiki.42.uz/api/page/Wireshark), [tcpdump](https://wiki.42.uz/api/page/tcpdump) — ulanish va handshake’ni kuzatish vositalari.
- [Network Sniffing](https://wiki.42.uz/api/page/Network-Sniffing), [Network Analysis](https://wiki.42.uz/api/page/Network-Analysis), [Timeout](https://wiki.42.uz/api/page/Timeout), [netstat](https://wiki.42.uz/api/page/netstat), [lsof](https://wiki.42.uz/api/page/lsof) — trafikni ko‘rish va TCP muammolarini tashxislash.
- [MITM](https://wiki.42.uz/api/page/MITM), [SSL Strip](https://wiki.42.uz/api/page/SSL-Strip), [HSTS](https://wiki.42.uz/api/page/HSTS), [SSL Certificate](https://wiki.42.uz/api/page/SSL-Certificate), [Let’s Encrypt](https://wiki.42.uz/api/page/Lets-Encrypt) — HTTPS himoyasi, sertifikat olish va noto‘g‘ri konfiguratsiya xavflari.

## Qidiruvda alohida maqola topilmagan mavzular

42Wiki qidiruv indeksida TCP retransmission, flow/congestion control, TIME_WAIT va TLS record layer uchun alohida, chuqur sahifalar topilmadi. TLS Handshake sahifasi ham qisqa atama izohi. Bu mavzularni standart RFC’lardan o‘rganamiz; 42Wiki’dagi bog‘liq umumiy sahifalar esa kirish va qo‘shimcha kontekst beradi.

## Wiki sahifalarini to‘g‘ri talqin qilish

42Wiki’dagi TCP maqolasi handshake’ni SYN → SYN-ACK → ACK deb ko‘rsatadi; bu kirish uchun foydali. Ammo segment/paket, byte stream va TCP’ning oqim boshqaruvi bilan congestion control’i batafsil ajratilmagan. UDP ham o‘z-o‘zidan “tezroq” degani emas; ilovaga reliability’ni o‘zi boshqarish imkonini beradi.

42Wiki TLS/TLS 1.3 sahifalari foydali umumiy tasvir beradi, lekin TLS 1.3’ning aniq xabarlar tartibi uchun yetarli emas. Odatda ClientHello va ServerHello’da key_share kelishiladi; so‘ng server EncryptedExtensions, (ixtiyoriy CertificateRequest), Certificate, CertificateVerify va Finished yuboradi. Client sertifikatni tekshirib, o‘z Finished’ini yuboradi.

TLS 1.3 haqida ikki muhim tuzatish:

- RFC 9846 (2026) RFC 8446’ni almashtirgan, versiya raqami 1.3 bo‘lib qolgan; shuning uchun 2018-yildagi matn hozirgi so‘nggi matn emas.
- “TLS 1.3 faqat (EC)DHE qiladi va har doim forward secrecy beradi” degan umumlashma eskirgan: hozirgi standart KEM asosidagi almashuvni ham qamraydi; PSK-only rejimida application data uchun forward secrecy bo‘lmasligi mumkin.

TCP handshake, sequence raqamlari va SYN’ning bitta raqam joy egallashi bo‘yicha aniqlashtirish uchun [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293.html); TLS 1.3’ning joriy qoidalari va xabarlari uchun [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846.html) asos qilib olinadi. 42Wiki’dagi sodda misollar konsepsiyani o‘rgatadi; RFC esa aniq standart.
