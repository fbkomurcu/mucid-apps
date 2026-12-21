# Ferah Kalkan — uzaktan engel listesi (liste.json)

Bu klasör GitHub Pages'te yayımlanır (`fbkomurcu/mucid-apps` reposu, `docs/ferahkalkan/`):

| Dosya | Adres | Ne işe yarar |
|---|---|---|
| `liste.json` | https://fbkomurcu.github.io/mucid-apps/ferahkalkan/liste.json | Uygulama güncellemesi beklemeden yeni siteleri / uygulamaları engellemek, yanlış engeli düzeltmek |
| `izin.html` | https://fbkomurcu.github.io/mucid-apps/ferahkalkan/izin.html | Kontrolcünün "İzin ver" sayfası (maildeki link) |

## Uygulama bu dosyayı nasıl kullanır?

- Günde bir kez (internet varken) ve Ayarlar → "Engel listesini şimdi güncelle" ile dosyaya bakar.
- Dosya değişmediyse hiçbir şey indirmez. `surum` telefondakinden **büyükse** dosyayı indirir ve hemen uygular.
  Yeniden başlatma gerekmez.
- `liste.json` uygulamaya gömülü büyük listelerin (yaklaşık 1,3 milyon alan adı) **yerine geçmez, onlara eklenir**.
  Gömülü listeden bir şey silmek gerekirse alan adını `izinli` listesine yazın.
- Dosya bozuk olursa (JSON hatası) uygulama onu yok sayar ve elindeki listeyle çalışmaya devam eder. Geçersiz tek tek
  satırlar (yanlış yazılmış alan adı vb.) sessizce atlanır.
- İstek düz bir indirme isteğidir. Uygulama bu istekle hiçbir kişisel bilgi ya da cihaz kimliği göndermez.

## Biçim

```json
{
  "surum": 20261221,
  "engel": {
    "yasadisi_bahis": ["yenibahissitesi.com"],
    "yasal_bahis":    [],
    "sans":           [],
    "yetiskin":       [],
    "atlatma":        [],
    "tanisma":        []
  },
  "izinli": ["yanlislikla-engellenen-site.com"],
  "uygulamalar": {
    "vpn":            ["com.ornek.vpn"],
    "vpn_tarayici":   [],
    "klon":           [],
    "yasadisi_bahis": [],
    "yasal_bahis":    [],
    "sans":           []
  },
  "kelimeler": ["GUCLU yenikelime", "ZAYIF kisa", "ISTISNA betul"]
}
```

| Alan | Açıklama |
|---|---|
| `surum` | Tam sayı. **Her değişiklikte büyütün.** Tarih kullanmak kolaydır: `20261225`. Aynı gün ikinci değişiklik için iki hane ekleyin: `2026122502`. Bundan sonra da hep 10 haneli devam edin (`2026122601`), çünkü 8 haneli bir sayı 10 haneliden küçük kalır. En büyük değer 2147483647'dir. |
| `engel.<kategori>` | Engellenecek alan adları. Alt alan adları kendiliğinden engellenir: `ornek.com` yazınca `www.ornek.com` ve `m.ornek.com` da engellenir. `https://` ve `/` olmadan, yalnızca alan adını yazın. |
| `izinli` | Hiçbir zaman engellenmeyecek alan adları. Gömülü listedeki ve kelime kuralındaki yanlış engelleri düzeltir. **Dikkat:** buraya yazılan site bütün telefonlarda açılır. |
| `uygulamalar.<tür>` | Engellenecek uygulamaların paket adları. Paket adını Play'deki adresten alın (`...details?id=PAKET`). Tahmin etmeyin. |
| `kelimeler` | Alan adı kelime kuralları (`liste-kaynak/kelimeler.txt` ile aynı mantık). Her satır `TÜR kelime` biçimindedir. Kelime yalnızca küçük harf ve rakam içerebilir ve 3–30 karakter uzunluğunda olmalıdır. `GUCLU`: kelimeyi içeren her alan adı engellenir. `ZAYIF`: yalnızca kelime + 1-4 rakam kalıbı engellenir (ör. `imajbet345`). `ISTISNA`: bu kelimeyle başlayan alanlar kural dışında tutulur. |

Kategoriler ve davranışları `docs/LISTE_BICIMI.md`'de anlatılıyor:
- `yasal_bahis` ve `sans` yalnızca kontrolcü bu engelleri açık tuttuysa engellenir.
- `tanisma` yalnızca kontrolcü bu engeli açtıysa engellenir.
- Diğerleri her zaman engellenir.

Sınırlar:
- Dosya en çok 16 MB olabilir.
- Her listeden en çok 200.000 satır okunur.

## Nasıl güncellenir? (adım adım)

1. github.com/fbkomurcu/mucid-apps → `docs` → `ferahkalkan` → `liste.json` dosyasını açın.
2. Sağ üstteki kalem simgesine (**Edit this file**) tıklayın.
3. Alan adını ilgili listeye ekleyin. Satırların arasına virgül koyun, son satırdan sonra virgül koymayın:
   ```json
   "yasadisi_bahis": ["birinci.com", "ikinci.net"],
   ```
4. `surum` sayısını büyütün (ör. `20261221` → `20261225`).
5. Değişikliği kaydetmeden önce dosyanın bozulmadığını kontrol edin. Dosyanın tamamını https://jsonlint.com sayfasına
   yapıştırıp **Validate JSON**'a basın; "Valid JSON" yazmalı.
6. **Commit changes** düğmesine basın. 1-2 dakika içinde yayımlanır.
7. Denemek için telefonda Ayarlar → "Engel listesini şimdi güncelle"ye dokunun. "Engel listesi güncellendi (sürüm …)"
   yazmalı. Ana ekrandaki "Liste sürümü" satırı da yeni sayıyı gösterir.
   - GitHub Pages dosyayı 10 dakikaya kadar önbellekte tutabilir. Hemen güncellenmezse biraz sonra tekrar deneyin.

## Bilinmesi gerekenler

- **Uygulamalar ve Android paket görünürlüğü:** Android, bir uygulamanın başka uygulamaları görmesini kısıtlar.
  Ferah Kalkan şunları görebilir:
  - VPN hizmeti sunan bütün uygulamaları (o yüzden yeni VPN'ler `vpn` listesine eklenince hemen engellenir),
  - uygulamanın içindeki `<queries>` listesinde yazan paketleri.

  VPN hizmeti olmayan yeni bir uygulamayı (ör. bir bahis uygulaması ya da klon aracı) buraya ekleyebilirsiniz:
  - Ön plana geldiğinde engellenir.
  - Ancak bir sonraki uygulama sürümünde `<queries>` listesine de eklenene kadar ana ekrandaki "Kaldırılması gereken
    uygulamalar" kartında görünmeyebilir.

  Bunu kalıcı yapmak için paketi `liste-kaynak/uygulama_*.txt` dosyasına da ekleyin.
- **Gömülü listeye taşıma:** Yeni bir uygulama sürümü hazırlanırken `liste.json`'daki eklemeleri `liste-kaynak/`
  dosyalarına taşıyın ve `tools/liste/liste_derle.py` ile gömülü listeyi yeniden derleyin. Taşıdıktan sonra
  `liste.json`'dan silmek zorunlu değildir; aynı alanın iki listede olması sorun çıkarmaz.
- **Lisans:**
  - UT1 kaynaklı listelerden türetilen içerik CC BY-SA 4.0 ile paylaşılır (`docs/LISANSLAR.md`).
  - Elle eklediğiniz alan adları için ayrıca atıf gerekmez.
