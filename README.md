# Nuit Ambrée — scroll-driven 3D parfüm vitrini

Kurgusal **Éther Atelier** markası için hazırlanmış, scroll ile ilerleyen tek sayfalık bir lansman deneyimi. Ortadaki parfüm şişesi hazır bir 3D model değil; tamamen kodla (Three.js geometrileri ve fiziksel materyaller) üretiliyor.

**Canlı demo:** https://baranefe66.github.io/nuit-ambree/

> Kurgusal marka · Portföy çalışması

![Açılış, koyu tema](docs/hero-dark.png)

| Notalar (açık tema) | Zanaat (koyu tema) |
| --- | --- |
| ![](docs/notes-light.png) | ![](docs/craft-dark.png) |

## Neler var

- **Prosedürel 3D şişe**: Yuvarlatılmış dikdörtgenden extrude edilmiş cam gövde, `MeshPhysicalMaterial` transmission ile ışık kıran cam, opak sıvı, sekizgen altın kapak, canvas'a çizilmiş etiket.
- **Kendi ortam ışığı**: Harici HDRI yok. Koyu bir küre ve softbox panellerinden oluşan küçük bir sahne `PMREMGenerator.fromScene` ile environment map'e çevriliyor.
- **Scroll koreografisi**: Her bölüm geçişi açık `fromTo` değerleriyle tek bir `state` nesnesini tween'liyor. Render döngüsü sahneyi sadece bu nesneden okuyor, böylece tween'ler birbirinin başlangıç değerini ezmiyor.
- **Seri geçişi**: Sıvı rengi, emissive tonu, arka plan halesi ve sayfanın `--accent` rengi Ambrée, Rosée ve Noire arasında birlikte değişiyor.
- **Altın tozu**: 420 parçacıklı, additive blending kullanan `Points` sistemi.
- **Mikro etkileşimler**: Harf harf metin animasyonu (kendi split fonksiyonu), sayaçlar, mıknatıslı buton, özel cursor, intro perdesi, film grain.
- **Erişilebilirlik ve uyum**: Açık ve koyu tema (`prefers-color-scheme` ve `data-theme`), `prefers-reduced-motion`, mobil düzen, kütüphaneler yüklenmezse okunabilir düz metin.

## Teknolojiler

- [Three.js](https://threejs.org/) r160
- [GSAP](https://gsap.com/) 3.12 + ScrollTrigger
- Saf HTML, CSS ve JavaScript; build adımı yok

## Çalıştırma

Build adımı yok. Bir statik sunucuyla açman yeterli:

```bash
npx serve .
```

## Karşılaşılan sorunlar

- **Cam beyaz görünüyordu.** Three.js transmission pass'i, canvas şeffafken render hedefini yarı saydam beyazla temizliyor. Çözüm: canvas'ı opak yapıp temizleme rengini CSS temasından okumak, arka plan ışığını da sahneye bir düzlem olarak taşımak.
- **Scroll tween'leri birbirini bozuyordu.** Aynı özelliği tween'leyen ardışık `to()` çağrıları başlangıç değerlerini sayfa yüklenirken kaydediyordu. Hepsi `immediateRender: false` ile açık `fromTo()` çağrılarına çevrildi.

## Lisans

MIT
