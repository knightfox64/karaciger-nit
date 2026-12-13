# GastroSkor — Gastroenteroloji Skor Hesaplayıcı

Gastroenteroloji, hepatoloji, pankreas, endoskopi ve cerrahi risk skorları için Türkçe, tek dosyalık (index.html) bir hesaplayıcıdır. Kurulum ya da sunucu gerekmez; GitHub Pages üzerinde doğrudan çalışır.

## Bölümler (93 skor)

| Sekme | İçerik |
|---|---|
| Karaciğer (21) | Child-Pugh, MELD / MELD-Na / MELD 3.0, ALBI, EASL-CLIF ACLF, asit analizi (SAAG/SBP), FIB-4, APRI, NFS, Agile 3+/4, FAST, Baveno VII (LSM/SSM), Maddrey, Lille, GAHS, ABIC, BCLC, Milan/UCSF/Up-to-seven, PAGE-B, R faktörü, basitleştirilmiş OİH skoru, Mayo PSK |
| Pankreas (10) | BISAP, Ranson, Glasgow-Imrie, SIRS, APACHE II, modifiye Marshall + Revize Atlanta, Balthazar CTSI, modifiye CTSI, HAPS, IPMN (Kyoto 2024) |
| Bağırsak (11) | Mayo (tam/parsiyel), Truelove-Witts, Oxford/Travis, SCCAI, CDAI, HBI, Alvarado, AIR, modifiye Hinchey, C. difficile ciddiyeti, Roma IV İBS |
| Endoskopik (17) | Forrest, Los Angeles, Prag C&M, varisler (Baveno/Sarin), Zargar, Hill, Paris, NICE, JNET, Spigelman, BBPS, SES-CD, UCEIS, Mayo endoskopik alt skoru, Rutgeerts, eCura (mide ESD), kolorektal pT1 |
| Cerrahi Risk (26) | **Siroz / karaciğer cerrahisi:** VOCAL-Penn (kohort mortalitesi + resmi hesaplayıcı), Liver Frailty Index, Makuuchi (ICG-R15), sFLR/TELV/KGR, sirozda hepatektomi uygunluğu, ISGLS PHLF. **Genel:** ASA, RCRI, DASI, SORT, Caprini, POSSUM/P-POSSUM, ARISCAT, Charlson, mFI-5, Klinik Kırılganlık Ölçeği, NRS-2002, SARC-F, STOP-BANG, Apfel, Clavien-Dindo, CCI®, pankreatik fistül risk skoru, Mannheim Peritonit İndeksi, 50-50 kriteri, Cerrahi Apgar |
| Konsültasyon (8) | Üst GİS kanama, alt GİS kanama, akut pankreatit, akut kolanjit, akut kolesistit, koledok taşı (ASGE 2019), akut karaciğer yetmezliği, sirozda cerrahi risk — her biri hazır konsültasyon notu üretir |

## Özellikler

- **Ortak hasta verileri:** Yaş, bilirübin, INR, kreatinin gibi bir kez girilen değerler diğer skorlara otomatik taşınır.
- **Birim dönüşümü:** mg/dL ↔ µmol/L, g/dL ↔ g/L, BUN ↔ üre (mg/dL, mmol/L).
- **PDF çıktısı:** Her skorun kendi "PDF / Yazdır" düğmesi vardır; "Rapora ekle" ile birden fazla skor, hasta bilgileriyle birlikte tek raporda toplanır. Yazdırma penceresinde "PDF olarak kaydet" seçilir.
- **Açık / koyu tema**, mobil uyumlu arayüz, skor arama (kısayol: `/`).
- **Doğrudan bağlantı:** Her skorun kendi adresi vardır (ör. `.../#meld`, `.../#k_ugib`).
- **Gizlilik:** Veriler yalnızca tarayıcı sekmesinde (sessionStorage) tutulur; sekme kapanınca silinir, hiçbir sunucuya gönderilmez.

## GitHub Pages'te yayınlama

1. Yeni bir depo oluşturun ve `index.html` ile bu `README.md` dosyasını yükleyin.
2. Settings → Pages → Source: "Deploy from a branch", Branch: `main` / `(root)`.
3. Birkaç dakika içinde `https://<kullanıcı-adı>.github.io/<depo-adı>/` adresinde yayında olur.

## Uyarı

Bu araç klinik karar desteği amaçlıdır; sonuçlar hasta değerlendirmesinin yerini tutmaz, nihai karar hekime aittir. Her skorun kaynağı hesaplayıcının altında belirtilmiştir.
