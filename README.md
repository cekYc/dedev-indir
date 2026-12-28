# Dedev

[![Son Sürüm](https://img.shields.io/github/v/release/cekYc/dedev-indir?color=blue&label=Son%20S%C3%BCr%C3%BCm)](https://github.com/cekYc/dedev-indir/releases/latest)
[![Windows İndir](https://img.shields.io/badge/%C4%B0ndir-Dedev.exe-brightgreen?logo=windows)](https://github.com/cekYc/dedev-indir/releases/latest/download/Dedev.exe)

Arkadaşlarınla aynı proje üzerinde **canlı** çalışmak için Windows uygulaması ve VS Code
eklentisi. Sunucu yok, hesap yok: projeyi paylaşan kişinin bilgisayarı oturumu yönetir,
diğerleri tek seferlik bir kodla doğrudan ona bağlanır.

> Bu repo yalnızca indirme ve kullanım belgeleri içindir; uygulamanın kaynak kodu ayrı bir repodadır.

## İndir

| Dosya | Açıklama |
|---|---|
| [**Dedev.exe**](https://github.com/cekYc/dedev-indir/releases/latest/download/Dedev.exe) | Windows uygulaması. Kurulum yok, tek dosya; VS Code eklentisini de içinde taşır. |
| [Dedev-windows-x64.zip](https://github.com/cekYc/dedev-indir/releases/latest/download/Dedev-windows-x64.zip) | Aynı uygulama, zip olarak. |
| [dedev-vscode-*.vsix](https://github.com/cekYc/dedev-indir/releases/latest) | VS Code eklentisi; yalnızca elle kurmak istersen. |

Windows ilk açılışta "bilgisayarınızı korudu" (SmartScreen) derse: *Ek bilgi → Yine de
çalıştır*. Uygulama imzasız olduğu için bu uyarı çıkabilir.

**Arkadaşlarla adım adım kullanım (Radmin VPN ile): [KULLANIM.md](KULLANIM.md)**

## Neler yapar?

- **Bütün proje klasörü paylaşılır.** Katılan kişiye önce klasörün tamamı hızlıca iner,
  sonra herkesin kaydettiği her şey diğerlerine gider: yeni dosyalar, yeniden adlandırmalar,
  silmeler dahil. `node_modules`, `venv`, `.git` ve `.gitignore`'daki dosyalar paylaşılmaz.
- **Kaydedilmemiş çalışman korunur.** Sen bir dosyada çalışırken arkadaşın aynı dosyayı
  kaydederse senin dosyana dokunulmaz; sen kaydettiğinde iki sürüm kendiliğinden birleşir.
- **Çakışmalarda VS Code'un birleştirme ekranı açılır.** İkiniz aynı satırı farklı
  değiştirdiyseniz hangisini alacağını seçersin.
- **Tek tıkla geri alma:** Beğenmediğin bir birleştirmeyi *Birleştirmeyi Geri Al* ile geri alırsın.
- **Güvenli silme:** Arkadaşın, sende kaydedilmemiş değişiklikleri olan bir dosyayı silerse
  önce sana sorulur.
- **VS Code'da görünür:** Kim hangi dosyada ve hangi satırlarda çalışıyor, hangi satırlar az
  önce değişti, hepsi editörün içinde.
- **Şifreli:** Tüm trafik uçtan uca şifrelenir; paylaşım kodu ağda hiç dolaşmaz.

## VS Code eklentisi

`Dedev.exe` ilk açılışta VS Code'u bulursa eklentiyi kurmayı önerir. İstediğin zaman pencerenin
sağ üstündeki **VS Code eklentisini kur** düğmesiyle de kurabilirsin. Kurduktan sonra VS Code'u
yeniden aç; durum çubuğunda **Dedev** görünür. Eklentinin çalışması için Dedev'in açık olması
(tepside durması) gerekir. Cursor, VSCodium ve VS Code Insiders'a da kurulur.

## Farklı evlerden bağlanmak

- **Aynı ev/ofis ağında:** yalnızca kod yeterli.
- **Farklı evlerde:** en kolay yol Radmin VPN, Tailscale ya da ZeroTier gibi bir sanal ağ.
  Dedev sanal ağ adresini davete kendiliğinden ekler. Ayrıntılar: [KULLANIM.md](KULLANIM.md).
- **Sanal ağ olmadan:** Pencerede *İnternetten katılıma izin ver* açılırsa Dedev, modemden
  portu açmasını ister (UPnP/NAT-PMP) ve IPv6'yı da dener. Bu, internet sağlayıcına ve modem
  ayarlarına bağlıdır. Sağlayıcın CGNAT kullanıyorsa çalışmaz; Dedev bunu fark edip söyler.

## Gereksinimler

- Windows 10 veya 11. Ayrıca bir şey kurmak gerekmez.
- Oturumdaki herkes aynı Dedev sürümünü kullanmalı.
- Oturum, paylaşan kişinin Dedev'i açık olduğu sürece sürer.

## Lisans

Dedev [MIT lisansıyla](LICENSE) dağıtılır. `Dedev.exe` içindeki diğer yazılımlar (LGPLv3 lisanslı
pystray dahil) için: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
