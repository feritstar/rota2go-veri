# Rota2Go veri

Rota2Go uygulamasının internetten indirdiği herkese açık veriler. Uygulama kodu bu depoda değildir.

| Klasör | İçerik | Güncelleme |
|---|---|---|
| `data/epdk/` | Türkiye şarj istasyonları (EPDK Şarj@TR Serbest Erişim Platformu) | Her gece 04:17 (`.github/workflows/epdk.yml`) |
| `data/osm/` | Dinlenme tesisleri, akaryakıt istasyonları, il/ilçe merkezleri (OpenStreetMap) | Her pazartesi 05:41 (`.github/workflows/osm-poi.yml`) |
| `data/prices/` | Şarj işletmecilerinin fiyatları | Elle |
| `data/campaigns/` | Doğrulanmış şarj kampanyaları (yalnız resmi kaynaklar) | Haftalık |

Telefonlar EPDK'ya ya da Overpass'a bağlanmaz; yalnız bu depodaki dosyaları indirir.

## Lisanslar

- `data/epdk/*`: EPDK Şarj@TR Serbest Erişim Platformu verisinden türetilmiştir.
- `data/osm/*`: © OpenStreetMap katkıcıları, Open Database License (ODbL) 1.0.
- `data/prices/*`, `data/campaigns/*`: işletmecilerin ve kampanya sahiplerinin herkese açık duyurularından derlenmiştir; her kaydın kaynağı dosyada yazılıdır.
- `tools/*` betikleri ve bu belge: © 2026 ZeyLa. Tüm hakları saklıdır.
