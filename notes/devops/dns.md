# DNS: domen nomidan tarmoq xizmatigacha

> **Holat:** O‘qib chiqilgan, amaliy buyruqlarni o‘z muhitida tekshirish kerak  
> **Yo‘nalish:** DevOps / tarmoqlar

## 1. DNS nima?

**Domain Name System (DNS)** — domen nomlari bilan ularga tegishli ma’lumotlarni bog‘laydigan taqsimlangan nomlash tizimi va so‘rov-javob protokoli. `api.example.com` uchun IP manzil so‘rash eng tanish holat, lekin DNS faqat IP qidiruvi emas: u pochta serverlari, xizmat topish, imzolash kalitlari va boshqa turdagi ma’lumotlarni ham saqlaydi. DNS markazlashgan bitta “telefon kitobi” emas; ma’lumotlar zonalarga ajratilib, vakolatli serverlar orasida delegatsiya qilinadi va resolver’lar natijalarni vaqtincha cache qiladi. [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034.html), [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035.html), [RFC 9499](https://www.rfc-editor.org/rfc/rfc9499.html)

DNS nomlari ierarxik. `www.example.com.` nomining o‘ng tomonidagi nuqta DNS ildizini bildiradi; odatiy yozuvda bu yakuniy nuqta tashlab ketiladi. Daraxt yuqoridan pastga **root (`.`) → TLD (`.com`) → `example.com` → `www.example.com`** ko‘rinishida o‘qiladi. Domenlar daraxti va DNS zonalari bir xil tushuncha emas: zona — vakolatli boshqaruv va delegatsiya chegarasi. Masalan, `example.com` zonasi `shop.example.com` subdomenini boshqa tashkilotga topshirishi mumkin. [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034.html)

## 2. So‘rovga kim javob beradi?

- **Stub resolver** — ilova yoki operatsion tizimdagi sodda mijoz. Odatda u DNS daraxtini o‘zi aylanmaydi, konfiguratsiyadagi recursive resolver’dan yordam so‘raydi.
- **Recursive resolver** — mijoz nomidan to‘liq javobni topishga urinadi. U cache’dan javob berishi, boshqa DNS serverlariga so‘rov yuborishi yoki xato qaytarishi mumkin.
- **Authoritative name server** — o‘zi xizmat qiladigan zona uchun rasmiy DNS ma’lumotlarini beradi. U odatda boshqa zonalarni mijoz nomidan qidirib yurmaydi.
- **Root va TLD serverlari** — ko‘pincha yakuniy A/AAAA manzilni emas, keyingi zonaning qayerdaligi haqidagi referral/delegatsiya javobini beradi.

**Recursive query** deganda mijoz resolver’dan yakuniy javobni topib berishni so‘rashi tushuniladi. **Iterative resolution** davomida resolver root, TLD va authoritative serverlardan ketma-ket referral olib, savolni o‘zi davom ettiradi. Atamalar ko‘pincha chalkashadi: foydalanuvchining kompyuteri odatda recursive resolver’ga recursive so‘rov beradi; recursive resolver esa DNS daraxti bo‘ylab iterativ so‘rovlar bajaradi. Cache’da yaroqli javob bo‘lsa, daraxt bo‘ylab yurishning hojati yo‘q. [RFC 9499](https://www.rfc-editor.org/rfc/rfc9499.html)

### Sovuq cache’dagi odatiy qidiruv

```mermaid
sequenceDiagram
    participant App as Ilova / stub resolver
    participant Rec as Recursive resolver
    participant Root as Root server
    participant TLD as .com TLD server
    participant Auth as example.com authoritative
    App->>Rec: www.example.com A? (recursive)
    Rec->>Root: www.example.com A? (iterative)
    Root-->>Rec: .com serverlariga referral
    Rec->>TLD: www.example.com A?
    TLD-->>Rec: example.com serverlariga referral
    Rec->>Auth: www.example.com A?
    Auth-->>Rec: A javobi va TTL
    Rec-->>App: yakuniy javob
```

Bu soddalashtirilgan yo‘l. Resolver’da root hints, delegatsiya, glue yoki kerakli yozuvlar cache’da bo‘lishi mumkin; CNAME zanjiri qo‘shimcha nomlarni yechishni talab qilishi mumkin. Shuning uchun haqiqiy so‘rovda har safar barcha uch darajadagi serverlarga murojaat qilinmaydi.

## 3. Resource Record — DNS’dagi yozuv birligi

DNS ma’lumotlari **Resource Record (RR)** to‘plamlari sifatida saqlanadi. RR’ning asosiy qismlari: egasi nomi (**NAME**), turi (**TYPE**), klass (**CLASS**, odatda `IN`), yashash muddati (**TTL**) va turga bog‘liq ma’lumot (**RDATA**). Bir nom va turga tegishli yozuvlar RRset bo‘lishi mumkin. DNS javob xabarida header hamda Question, Answer, Authority va Additional bo‘limlari bo‘ladi. [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035.html)

| Yozuv | Vazifasi | Misol mazmuni |
|---|---|---|
| `A` | IPv4 manzil | `192.0.2.20` |
| `AAAA` | IPv6 manzil | `2001:db8::20` |
| `CNAME` | Boshqa DNS nomiga alias | `www.example.com → web.example.net` |
| `MX` | Domen uchun pochta serveri va ustuvorligi | `10 mail.example.com` |
| `NS` | Zona uchun authoritative server(lar) | `ns1.example.net` |
| `SOA` | Zona bosh yozuvi: primary server, aloqa manzili, serial va timer’lar | zona boshqaruv ma’lumoti |
| `TXT` | Matnli ma’lumot; SPF/DKIM/verification kabi ishlatishlar | xizmatga bog‘liq matn |
| `PTR` | Reverse DNS’da manzildan nomga ko‘rsatkich | `host.example.com` |
| `SRV` | Xizmat, port va maqsad serveri | `_service._tcp.example.com` |
| `CAA` | Qaysi sertifikat beruvchilar sertifikat chiqarishi mumkinligi haqidagi siyosat | CA nomi |

`CNAME` nomni boshqa nomga yo‘naltiradi, IP manzil bermaydi; resolver undan keyingi nom uchun kerakli turdagi yozuvni qidiradi. DNS standartlariga ko‘ra CNAME mavjud egasi nomida odatda boshqa oddiy ma’lumotlar bilan yonma-yon bo‘lmaydi; shu sabab zona apex’iga (masalan, `example.com`) CNAME qo‘yish odatiy DNS modelida cheklangan. Ayrim DNS provayderlari `ALIAS` yoki `ANAME` kabi o‘ziga xos qulayliklar taklif qiladi; ular standart `CNAME` RR turi emas.

`MX` yozuvidagi raqam — ustuvorlik: kichik qiymat afzal ko‘riladi. `NS` yozuvi zonaning authoritative serverlarini ko‘rsatadi. `SOA`dagi serial zona versiyasini kuzatishga, refresh/retry/expire maydonlari esa secondary serverlar bilan sinxronlashga xizmat qiladi. `PTR` uchun IPv4 manzillar `in-addr.arpa`, IPv6 manzillar `ip6.arpa` ostidagi teskari nomlar orqali qidiriladi. Reverse DNS yozuvi alohida boshqariladi va u forward A/AAAA yozuviga avtomatik ravishda mos kelishi shart emas. [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035.html)

## 4. Delegatsiya, glue va authoritative javob

Ota zona child zonani **NS** yozuvlari orqali delegatsiya qiladi. Masalan, `.com` zonasi `example.com` authoritative serverlari haqida ma’lumot beradi. Agar `example.com` serveri `ns1.example.com` deb atalib, uning IP manzili ham aynan `example.com` zonasida bo‘lsa, resolver server manzilini bilish uchun delegatsiya qilingan zonaga kira olmay qolishi mumkin: manzilni topish uchun zona kerak, zonaga kirish uchun esa server manzili kerak. Ota zona shu aylanani uzish uchun tegishli **glue** manzil yozuvini referral javobining Additional bo‘limida berishi mumkin. Glue — child zonadagi authoritative A/AAAA yozuvining o‘rnini bosadigan umumiy ma’lumot emas; u delegatsiyani ishlatishga yordam beruvchi ota zonadagi ma’lumotdir. [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034.html)

Zona operatori authoritative xizmatni odatda bir nechta serverda saqlaydi. Primary/secondary sinxronlash, to‘g‘ri NS delegatsiyasi va serverlarning internetdan yetib borishi amaliy ishonchlilikning bir qismidir. Bir nechta NS yozuvi borligi o‘z-o‘zidan geografik mustaqillik yoki to‘g‘ri sozlangan failover’ni kafolatlamaydi.

## 5. TTL, cache va “DNS propagation”

**TTL** javobni cache’da qancha vaqtgacha qayta ishlatish mumkinligini sekundlarda bildiradi. Recursive resolver qolgan TTL’ni odatda kamaytirib mijozga ko‘rsatadi. Shu mexanizm latency va authoritative serverlarga yukni kamaytiradi; narxi — yozuv o‘zgarganidan keyin resolver’larda eski qiymat TTL tugaguncha saqlanib turishi mumkin. TTL’ni o‘zgartirish yangi qiymatni avvaldan cache’da turgan yozuvlarga ortga qarab tatbiq qilmaydi.

“DNS propagation” ko‘pincha o‘zgarishning hamma joyga birdan uzatilishini anglatgandek ishlatiladi. Amalda zona authoritative manbada yangilanadi; keyin delegatsiya, secondary serverlar sinxronlashi va avvalgi javoblarni saqlagan turli cache’lar o‘z TTL’lariga muvofiq yangilanadi. Ilovaning, OS’ning, brauzerning yoki lokal tarmoq resolver’ining o‘z cache qatlami ham bo‘lishi mumkin.

**Negative caching** ham mavjud bo‘lmagan javobni vaqtincha eslab qoladi. `NXDOMAIN` — so‘ralgan nom yo‘q; `NODATA` — nom bor, lekin so‘ralgan turdagi yozuv yo‘q. Odatda authoritative javobdagi SOA ma’lumotlari salbiy javob uchun TTL beradi. Demak, yangi qo‘shilgan yozuv ham oldin cache’langan NXDOMAIN muddati tugamaguncha ayrim mijozlarda ko‘rinmasligi mumkin. Resolution’dagi vaqtinchalik muvaffaqiyatsizliklar uchun ham negative caching qoidalari mavjud. [RFC 2308](https://www.rfc-editor.org/rfc/rfc2308.html), [RFC 9520](https://www.rfc-editor.org/rfc/rfc9520.html)

## 6. DNS transporti va portlar

Klassik DNS ko‘pincha UDP orqali **port 53** da ishlaydi. UDP kichik so‘rov-javoblarda kam xarajatli, ammo javob hajmi va tarmoq sharoiti cheklovlari bor. DNS xabari UDP’ga sig‘masa, server qisqartirilgan javob belgilashi mumkin; mijoz TCP bilan qayta urinishi mumkin. **TCP ham DNS’ning odatiy, standart qo‘llab-quvvatlanishi shart bo‘lgan transportidir**: zonani to‘liq ko‘chirish (AXFR), katta javoblar va boshqa holatlar uchun ishlatiladi. “DNS faqat UDP, TCP esa favqulodda holat” degan tasavvur noto‘g‘ri. [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035.html), [RFC 7766](https://www.rfc-editor.org/rfc/rfc7766.html), [RFC 9210](https://www.rfc-editor.org/rfc/rfc9210.html)

Maxfiylik uchun mijoz va recursive resolver orasidagi klassik ochiq DNS o‘rniga quyidagilar ishlatilishi mumkin:

- **DoT (DNS over TLS)** — DNS’ni TLS bilan himoyalab, odatda TCP/853 orqali olib boradi. [RFC 7858](https://www.rfc-editor.org/rfc/rfc7858.html)
- **DoH (DNS over HTTPS)** — DNS so‘rovlarini HTTPS ichida olib boradi; ko‘pincha HTTPS/443 bilan bog‘liq. [RFC 8484](https://www.rfc-editor.org/rfc/rfc8484.html)
- **DoQ (DNS over QUIC)** — DNS’ni QUIC transporti orqali shifrlangan kanalga joylaydi. [RFC 9250](https://www.rfc-editor.org/rfc/rfc9250.html)

Bu usullar **mijozdan tanlangan recursive resolver’gacha bo‘lgan kanalni** himoya qiladi. Ular ishonchli resolver tanlash zaruratini yo‘q qilmaydi; resolver so‘rov mazmunini ko‘ra oladi. Resolver’dan authoritative serverlargacha bo‘lgan keyingi so‘rovlar alohida transport himoyasiga ega bo‘lmasligi mumkin. DoH/DoT/DoQ va DNSSEC turli muammoni hal qiladi.

## 7. DNSSEC nima qiladi va nima qilmaydi?

Oddiy DNS javobi transport darajasida imzolanmagan bo‘lishi mumkin; yo‘ldagi tajovuzkor noto‘g‘ri javob kiritishga urinishi mumkin. **DNSSEC** zonadagi RRset’lar uchun raqamli imzolar va ishonch zanjirini qo‘shadi. Muhim yozuvlar: `DNSKEY` — ochiq kalit, `RRSIG` — RRset imzosi, `DS` — ota zonadan child zonadagi kalitga bog‘lanish. Validator root trust anchor’dan boshlab imzolar va delegatsiyalarni tekshiradi. DNSSEC tekshiruvi javob ma’lumoti ruxsat etilgan kalitlar zanjiri bilan autentifikatsiyalanganmi, degan savolga javob beradi. [RFC 4033](https://www.rfc-editor.org/rfc/rfc4033.html), [RFC 4034](https://www.rfc-editor.org/rfc/rfc4034.html), [RFC 4035](https://www.rfc-editor.org/rfc/rfc4035.html)

**DNSSEC shifrlash emas.** U DNS so‘rovini yashirmaydi, maxfiylik bermaydi va denial-of-service’ni bartaraf qilmaydi. DNSSEC yoqilgan, lekin noto‘g‘ri DS yoki yaroqsiz imzo bo‘lgan zona validator tomonidan `SERVFAIL`ga olib kelishi mumkin. DoT/DoH/DoQ esa kanal maxfiyligi va serverni autentifikatsiya qilishga qaratilgan. Bu texnologiyalarni birga qo‘llash mumkin, chunki vazifalari boshqacha. [RFC 4033](https://www.rfc-editor.org/rfc/rfc4033.html)

## 8. DNS xavfsizligi va amaliy xatarlar

- **Spoofing/cache poisoning:** soxta javobni resolver cache’iga kiritishga urinish. Resolver himoyalari va DNSSEC validation xatarni kamaytiradi, ammo barchasini yo‘q qilmaydi.
- **Amplification/reflection:** soxta manba IP bilan katta DNS javobini jabrlanuvchiga yuborishga xizmat qildirish. Ochiq recursion’ni cheklash va authoritative serverlarda rate limiting kabi amaliy himoyalar muhim.
- **DNS tunneling:** DNS so‘rov/javoblarini kutilmagan ma’lumot uzatish kanali sifatida ishlatish. Log, so‘rov nomlari, chastota va chiqish siyosatini kuzatish yordam beradi.
- **DNS rebinding:** host nomi turli IP javoblari, jumladan xususiy tarmoq manzillari orasida almashib, brauzerning ishonch chegaralarini suiiste’mol qilishi mumkin. DNS yagona himoya bo‘lmasligi kerak.
- **DNSSEC noto‘g‘ri sozlanishi:** eskirgan yoki mos kelmaydigan imzo/DS zanjiri domenni validation qiluvchi mijozlarda ishlamay qolishiga olib kelishi mumkin. O‘zgarishlarni registrar, parent zona va authoritative DNS bo‘ylab birga tekshirish lozim.

## 9. Ilova DNS’dan qanday foydalanadi?

Brauzer `https://www.example.com/` uchun odatda avval host nomining manzilini aniqlaydi. Keyin tarmoq steki tanlangan IP’ga transport ulanishini o‘rnatadi, so‘ng TLS orqali server sertifikati va shifrlangan sessiyani tekshiradi. HTTP/3 ishlatilsa, transport yo‘li TCP o‘rniga QUIC bo‘lishi mumkin; DNS yechimi baribir host tanlash jarayonining alohida bosqichi. DNS javobidagi IP TLS sertifikati to‘g‘riligini o‘zi isbotlamaydi: TLS hostname va sertifikat zanjirini tekshiradi. Ilova, OS cache’i yoki browser DoH ishlatishi mumkinligi sabab “DNS qidiruvi” har doim ko‘rinadigan UDP/53 paketiga teng emas.

## 10. DNS’ni tekshirish

`dig` (Linux/macOS; BIND utilities o‘rnatilgan muhitlarda) yozuv turi va javobning qo‘shimcha qismlarini ko‘rsatadi:

```bash
dig example.com A
dig example.com AAAA
dig example.com MX
dig example.com NS
dig example.com SOA
dig example.com TXT
dig -x 192.0.2.20
dig +trace www.example.com
dig @1.1.1.1 www.example.com A
dig +tcp www.example.com A
dig +dnssec www.example.com A
```

`+trace` delegatsiya zanjirini ko‘rishga yordam beradi. `@1.1.1.1` tanlangan resolver’ni belgilaydi. `+dnssec` DNSSEC ma’lumotini so‘raydi, lekin natija validator tomonidan tekshirilganini isbotlamaydi.

Windows’da:

```powershell
Resolve-DnsName www.example.com -Type A
Resolve-DnsName example.com -Type MX
Resolve-DnsName example.com -Type NS
nslookup www.example.com
ipconfig /displaydns
```

`resolvectl status` Linux’da systemd-resolved’ning DNS konfiguratsiyasini ko‘rsatadi; hamma distributivda mavjud emas.

### Diagnostika tartibi

1. Nom va yozuv turini tekshiring: `A`, `AAAA`, `CNAME`.
2. Javobni lokal va boshqa recursive resolver’dan solishtiring.
3. TTL, `ANSWER`/`AUTHORITY` bo‘limlari va javob kodi (`status`)ni ko‘ring.
4. `NXDOMAIN`, `NODATA`, `SERVFAIL`, `REFUSED` va timeout’ni farqlang.
5. `SERVFAIL` bo‘lsa, authoritative serverlar, delegatsiya, DNSSEC va resolver log’larini tekshiring.
`+trace` delegatsiya zanjirini ko‘rishga yordam beradi. `@1.1.1.1` tanlangan resolver’ni belgilaydi. `+dnssec` DNSSEC ma’lumotini so‘raydi, lekin natija validator tomonidan tekshirilganini isbotlamaydi.
7. Resolver, OS va brauzer cache’larini ham hisobga oling.

| Natija | Umumiy ma’nosi |
|---|---|
| `NOERROR` va javob | So‘rov muvaffaqiyatli; javob bo‘limini tekshiring. |
| `NOERROR`, lekin Answer bo‘sh | Ko‘pincha so‘ralgan turdagi RR yo‘q (`NODATA`) yoki referral konteksti. |
| `NXDOMAIN` | So‘ralgan nom yo‘q, degan salbiy javob. |
| `SERVFAIL` | Resolver so‘rovni muvaffaqiyatli tugata olmadi; bu “domen yo‘q” degani emas. |
| `REFUSED` | Server so‘rovni siyosat yoki ruxsat sababli bajarmadi. |
| Timeout | Javob kelmadi; DNS server, tarmoq, firewall, routing yoki transport muammosi bo‘lishi mumkin. |

## 11. Esda qoladigan model

DNS — **ierarxik va delegatsiya qilingan taqsimlangan ma’lumotlar bazasi**, mijoz esa odatda shu bazani o‘zi aylanmaydi: recursive resolver’dan yordam oladi. Resolver authoritative javobni cache qilishi mumkin; TTL cache hayotini belgilaydi. UDP/53 odatiy, TCP/53 ham DNS’ning to‘liq qo‘llab-quvvatlanadigan transportidir. DNSSEC javob yaxlitligi va manbasini tekshiradi, DoT/DoH/DoQ esa mijoz bilan resolver orasidagi transportni shifrlaydi. Bu qatlamlarni ajratib tushunish DNS’dagi ko‘p muammolarni aniqroq tashxislashga yordam beradi.

## Manbalar

- 42Wiki: [DNS](https://wiki.42.uz/DNS.md) — boshlang‘ich tushuncha va amaliy yo‘nalish.
- IETF: [RFC 1034 — DNS concepts and facilities](https://www.rfc-editor.org/rfc/rfc1034.html), [RFC 1035 — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035.html).
- IETF: [RFC 9499 — DNS terminology](https://www.rfc-editor.org/rfc/rfc9499.html), [RFC 2308 — negative caching](https://www.rfc-editor.org/rfc/rfc2308.html), [RFC 9520 — negative caching of resolution failures](https://www.rfc-editor.org/rfc/rfc9520.html).
- IETF: [RFC 7766 — DNS over TCP](https://www.rfc-editor.org/rfc/rfc7766.html), [RFC 9210 — operational requirements for DNS transport](https://www.rfc-editor.org/rfc/rfc9210.html).
- IETF: [RFC 4033 — DNSSEC introduction](https://www.rfc-editor.org/rfc/rfc4033.html), [RFC 4034 — DNSSEC record types](https://www.rfc-editor.org/rfc/rfc4034.html), [RFC 4035 — DNSSEC protocol changes](https://www.rfc-editor.org/rfc/rfc4035.html).
- IETF: [RFC 7858 — DNS over TLS](https://www.rfc-editor.org/rfc/rfc7858.html), [RFC 8484 — DNS over HTTPS](https://www.rfc-editor.org/rfc/rfc8484.html), [RFC 9250 — DNS over QUIC](https://www.rfc-editor.org/rfc/rfc9250.html).
