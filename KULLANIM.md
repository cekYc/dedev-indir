# Dedev kullanım talimatı (Radmin VPN ile)

Bu talimat, farklı evlerdeki arkadaşlarla Dedev'i Radmin VPN üzerinden kullanmak içindir.
Bir kişi projeyi **paylaşır** (oturumu o yönetir), diğerleri **katılır**.

---

## 1. Bir kerelik kurulum (herkes)

1. **Radmin VPN:** <https://www.radmin-vpn.com> adresinden indir ve kur. Hesap açmak gerekmez.
2. **Dedev:** <https://github.com/cekYc/dedev-indir/releases/latest> sayfasından `Dedev.exe`'yi indir.
   Kurulum yok; istediğin bir klasöre koyup çift tıkla.
   - Windows "bilgisayarınızı korudu" (SmartScreen) derse: **Ek bilgi → Yine de çalıştır**.
   - Herkes **aynı sürümü** kullanmalı (pencerenin en altında yazar).
3. **VS Code eklentisi:** Dedev'i ilk açtığında VS Code kuruluysa
   *"Dedev eklentisi kurulu değil, şimdi kurulsun mu?"* diye sorar → **Evet**.
   Sormazsa pencerenin sağ üstündeki **VS Code eklentisini kur** düğmesine bas (tepsi
   menüsünde de var). Ardından VS Code'u kapatıp aç; durum çubuğunun solunda **Dedev** görünür.
4. **Adını yaz:** Dedev penceresinde *Adın* kutusuna diğerlerinin göreceği adı yaz (ör. `melih`).

## 2. Radmin ağını kur

**Paylaşan:** Radmin VPN → **Ağ → Yeni ağ oluştur** (İngilizce arayüzde *Network → Create
new network*) → ağ adı (ör. `dedev-eray`) ve şifre → **Oluştur**. Ağ adını ve şifreyi
arkadaşlarına gönder.

**Katılanlar:** Radmin VPN → **Ağ → Mevcut ağa katıl** (*Network → Join an existing network*)
→ aynı ağ adı ve şifre.

Radmin'in listesinde herkesin bilgisayarı yeşil noktayla görünmeli. Dedev penceresinin en alt
satırında da `Radmin VPN: 26.x.x.x` yazar.

---

## 3. Paylaşan ne yapar?

1. Dedev'i aç. Radmin VPN açık ve ağa bağlı olsun.
2. **Klasör seç ve paylaş…** düğmesine bas (VS Code'da: durum çubuğundaki **Dedev** →
   *Bu klasörü paylaş*) ve proje klasörünü seç.
3. **İlk paylaşımda** Windows "erişime izin verilsin mi?" diye sorar:
   **hem "Özel ağlar" hem "Ortak ağlar" kutusunu işaretle** → *Erişime izin ver*.
   Radmin ağı Windows'ta "Ortak" sayılır; bu kutu işaretli değilse arkadaşların bağlanamaz.
4. **Davet** panoya kopyalanır; arkadaşlarına gönder (WhatsApp, Discord...). Davet kodu ve
   bilgisayarının adreslerini, Radmin adresi dahil, birlikte taşır:
   `K7QM-2XPA@192.168.1.100:47800,26.12.34.56:47800`. Sonradan yeniden kopyalamak için
   oturumu seçip **Daveti kopyala**.
5. Projeyi VS Code'da aç ve çalışmaya başla.

> Oturum, senin Dedev'in açık olduğu sürece sürer. Pencereyi kapatınca Dedev tepside
> çalışmaya devam eder; **Çıkış** dersen oturum herkes için biter (dosyalar herkeste kalır).

## 4. Katılan ne yapar?

1. Dedev'i aç. Radmin VPN açık ve aynı ağa bağlı olsun.
2. *Koda katıl* kutusuna arkadaşının gönderdiği daveti olduğu gibi yapıştır → **Katıl**
   (VS Code'da: *Dedev: Koda katıl…*). Yalnızca kodu (`K7QM-2XPA`) yazmak da çoğunlukla
   yeter.
3. Projenin bilgisayarında hangi klasörün içine kopyalanacağını seç. Boş bir yer seçmen en
   iyisi; proje oraya `proje-adı` klasörü olarak iner.
4. O klasörü VS Code'da aç (*Dosya → Klasör Aç*; VS Code içinden katıldıysan çıkan
   **Klasörü Aç** düğmesi). Hazırsın.

---

## 5. Birlikte çalışırken

- **Kaydettiğin anda herkese gider.** Ctrl+S yeter; ayrı bir "gönder" yok.
- **Durum çubuğu:** `Dedev: K7QM-2XPA (3 Kişi)`. Biri kaydederken
  *"Melih hesap.py dosyasını kaydetti…"* yazar.
- **Kim nerede:** Gezginde dosyanın yanında **M** (Melih o dosyada); kenar çubuğundaki renkli
  şerit Melih'in çalıştığı satırlar.
- **Değişen satırlar** kısa süre parlar, sağında `# melih az önce güncelledi (11:58)` yazar.
- **Sen kaydetmeden Melih kaydettiyse** dosyanın üstünde bir çubuk çıkar:
  - **Farkları Yan Yana Gör:** onun sürümüyle seninkini karşılaştır.
  - **Kaydetmeden Şimdi Birleştir:** onun değişikliklerini senin metnine al.
  - **Melih'in Sürümünü Yoksay:** senin sürümün geçerli olsun.
  - Hiçbirine basmazsan da sorun yok: **kaydettiğinde ikisi kendiliğinden birleşir.**
- **İkiniz aynı satırı farklı değiştirdiyseniz** VS Code'un birleştirme ekranı açılır: her
  çakışmada hangisini (ya da ikisini) alacağını seç → **Complete Merge** (*Birleştirmeyi
  Tamamla*).
- **Birleştirme beğenmediysen:** bildirimde ya da dosyanın üstünde **Birleştirmeyi Geri Al**.
  Eski hâller ayrıca `.dedev/history` klasöründe durur.
- **Biri, sende kaydedilmemiş değişiklikleri olan bir dosyayı silerse** sorulur:
  **Kopyamı Koru** (dosya herkese geri gelir) ya da **Sil**.
- `node_modules`, `venv`, `.git` gibi klasörler ve `.gitignore`'daki dosyalar paylaşılmaz.

## 6. Bitirmek

- **Katılan:** Dedev penceresinde oturumu seç → **Ayrıl** (VS Code menüsünde
  *Oturumdan ayrıl*). Dosyalar sende kalır.
- **Paylaşan:** **Paylaşımı bitir**. Oturum herkes için kapanır.
- Bir sonraki sefer yeni bir kod üretilir; eski kod çalışmaz.

---

## Sorun giderme

| Sorun | Çözüm |
|---|---|
| "Bu koda ait bir oturum bulunamadı" | Yalnızca kodu yazdıysan paylaşandan **daveti** (*Daveti kopyala*) iste ve onu yapıştır. Radmin'de ikinizin de aynı ağa bağlı olduğunu kontrol et. |
| "Paylaşan bilgisayara bağlanılamadı" | Paylaşanın Windows güvenlik duvarında Dedev'e **Ortak** ağlar için izin verilmeli: *Windows Güvenlik → Güvenlik duvarı ve ağ koruması → Uygulamanın güvenlik duvarından geçmesine izin ver → Ayarları değiştir*, listede **Dedev** satırında **Ortak** kutusunu işaretle (adlar Windows sürümüne göre biraz farklı olabilir). |
| Alt satırda `Radmin VPN: 26…` yazmıyor | Radmin VPN açık ve ağa bağlı mı? Dedev'i Radmin bağlandıktan sonra yeniden aç. |
| "Dedev sürümleri uyumsuz" | Herkes Releases sayfasındaki en son `Dedev.exe`'yi kullansın. |
| VS Code'da Dedev görünmüyor | Dedev penceresinde **VS Code eklentisini kur**, sonra VS Code'u kapatıp aç. Dedev'in çalışıyor olması gerekir. |
| Bağlantı yavaş | Radmin bazen trafiği kendi sunucusu üzerinden aktarır; çalışır ama biraz yavaştır. |
