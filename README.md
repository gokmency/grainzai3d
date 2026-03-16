# Grainz3D AI

Grainz3D AI, metinden CAD ve 3D içerik üreten, tarayıcı tabanlı bir üretken tasarım aracıdır. Metin prompt’larıyla parametrik modeller oluşturmanıza, önizlemenize ve indirmeye hazır hale getirmenize yardımcı olur.

## Özellikler

- Metin tabanlı CAD / 3D model üretimi
- Parametrik düzenleme paneli
- Mesh ve görüntü önizleme
- Supabase tabanlı backend ve auth
- OpenRouter üzerinden Gemini ve Claude modelleri

## Geliştirme

Projeyi lokal ortamda çalıştırmak için:

```bash
git clone https://github.com/gokmency/grainzai3d.git
cd grainzai3d
npm install

# .env.local dosyanı doldur (Supabase URL + anon key, OPENROUTER_API_KEY vb.)
npm run dev
```

Production deploy için proje Vercel ve Supabase ile çalışacak şekilde yapılandırılmıştır.

