# TCP va TLS: noldan chuqur o‘rganish

Maqsad: brauzer yoki backend client serverga ulanganida TCP ulanishi qanday ochilishi, TLS qanday tekshiruv va kalitlar bilan xavfsiz kanal yaratishini tushunish; oxirida haqiqiy ulanishni terminalda tahlil qilish.

## Darslar

- [ ] 0. Tarmoq poydevori: client/server, DNS, IP, port, socket va qatlamlar.
- [ ] 1. TCP nimani kafolatlaydi: byte stream, sequence/ack, qayta uzatish, tartib.
- [ ] 2. TCP three-way handshake: SYN, SYN-ACK, ACK; sequence raqamlari va holatlar.
- [ ] 3. TCP oqim boshqaruvi, congestion control, yopilish va TIME_WAIT.
- [ ] 4. TLS nima uchun kerak: maxfiylik, yaxlitlik, autentifikatsiya va hujum modeli.
- [ ] 5. Kriptografiya asosi: symmetric/asymmetric, hash, MAC, imzo, ephemeral key exchange.
- [ ] 6. Sertifikat va PKI: CA zanjiri, hostname/SAN, muddat va ishonch store.
- [ ] 7. TLS 1.3 handshake: ClientHello’dan Finished va application data’gacha.
- [ ] 8. TLS key schedule va record layer: traffic key, AEAD va transcript.
- [ ] 9. TLS 1.2 va 1.3 farqlari, ALPN, SNI, resumption va 0-RTT.
- [ ] 10. Amaliy kuzatish: curl, openssl s_client va Wireshark/tshark.
- [ ] 11. Nosozliklarni tahlil qilish: DNS, TCP timeout/refused/reset, sertifikat va cipher xatolari.
- [ ] 12. Yakuniy mashq: HTTPS so‘rovini paketlar va loglar bo‘yicha boshidan oxirigacha tushuntirish.

Har bir mavzuni suhbatda bosqichma-bosqich o‘tamiz. Tushuncha va mashq amalda tekshirilgandan keyin tegishli katak belgilanadi.

## Hozirgi tushuncha xaritasi

~~~text
Ilova (masalan HTTP)
        ↓
TLS: peer’ni tekshiradi, kalitlar hosil qiladi, ilova ma’lumotini himoya qiladi
        ↓
TCP: ikki endpoint orasida tartibli, ishonchli byte stream beradi
        ↓
IP: paketlarni manzillar orasida yo‘naltiradi
        ↓
Link: mahalliy tarmoq bo‘ylab uzatadi
~~~

Bu kurs odatiy HTTPS over TCP holatidan boshlanadi. HTTP/3 esa QUIC transportidan foydalanadi; uni keyin alohida solishtiramiz.

## Asosiy standartlar

- [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293.html), jumladan §3.5 connection establishment.
- [RFC 9846 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc9846.html), TLS 1.3 uchun 2026-yil dekabr holatidagi yangilangan standart; RFC 8446’ni almashtiradi.
- [RFC 8446 — TLS 1.3, oldingi nashr](https://www.rfc-editor.org/rfc/rfc8446.html), ko‘p darsliklarda uchraydi; RFC 9846 uning kichik, orqaga mos yangilanishi.