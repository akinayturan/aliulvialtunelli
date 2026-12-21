# Ali Ulvi Altunelli — Sanatçı Sayfası

Yazar ve yönetmen **Ali Ulvi Altunelli** için hazırlanmış, tek sayfalık (single-page) sanatçı / portfolyo web sitesi.

🔗 **Canlı:** https://aliulvialtunelli.sub.fyi
🎬 **IMDb:** https://www.imdb.com/name/nm16450509/
📺 **YouTube:** https://www.youtube.com/@aliulvialtunelli6040

## İçerik

- **Biyografi** ve karakalem portre
- **Filmografi**, üç grup hâlinde: *Kısa Filmler*, *Fragmanlar*, *Ödül Töreni*
- Videolar: tıklamayla yüklenen (click-to-play) YouTube gömücüleri — `youtube-nocookie` ile
- **Ödül:** International Istanbul The Writers Journey Film Festival — En İyi Drama Senaryosu (Ulusal Kategori)

### Filmografi

| Yıl | Yapım | Tür |
|-----|-------|-----|
| 2019 | Tekerrür | Kısa film |
| 2022 | THEMIS | Kısa film |
| 2023 | Şimdiki Aklım Olsa / In Hindsight | Kısa film |
| 2024 | Karanlık / Darkness | Kısa film |

## Teknoloji

Bağımlılık yok — derleme adımı yok. Tek dosya: `index.html` (gömülü CSS + vanilla JS) ve `assets/`. Vercel üzerinde statik olarak yayınlanır.

## Erişilebilirlik (WCAG 2.1 AA)

- Ölçülmüş renk kontrastı (gövde metni 17.7:1, ikincil 9.2:1 — AAA; en soluk etiket 5.7:1 — AA)
- **Yüksek kontrast modu** — kullanıcı düğmesi + `prefers-contrast: more` otomatik algılama, `localStorage` ile kalıcı
- **Yazı boyutu ölçeği (A− / A+)** — tüm tipografi `rem` tabanlı, 5 seviye
- Skip-link, `aria-live` durum bildirimleri, `aria-label` / `aria-labelledby` ile landmark ve bölüm adları
- `:focus-visible` odak halkaları; oynatıcı açılınca odak `iframe`'e taşınır
- `prefers-reduced-motion` tüm animasyon ve geçişleri kapatır
- Dekoratif SVG'ler `aria-hidden`; İngilizce film adları `lang="en"`; tüm görsellerde `alt`

## Yerel çalıştırma

```bash
python3 -m http.server 8080
# http://localhost:8080
```

## Deploy

```bash
npx vercel deploy --prod
```

## Notlar

- Portre görseli (`assets/portrait.jpg`), sanatçının kendi karakalem çiziminin site paletiyle (koyu + altın) uyum için sepya duotona dönüştürülmüş hâlidir.
- Video ve künye bilgileri IMDb ve YouTube kanalından doğrulanmıştır.
