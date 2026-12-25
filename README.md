# Müzik Halkası

Spotify'da çalan şarkıyı tam ekran bir görsele çeviren web uygulaması: kapağın renginde dönen halka, kelime kelime canlanan sözler, önceki ve sıradaki şarkılar.

**Aç:** https://emreww.github.io/muzik-halkasi/

## Kullanım

1. Sayfayı aç, **Giriş yapmadan dene** ile bak.
2. [Spotify Dashboard](https://developer.spotify.com/dashboard)'da kendi uygulamanın **Redirect URIs** kısmına `https://emreww.github.io/muzik-halkasi/` ekle.
3. **Client ID**'yi sayfaya yapıştırıp giriş yap. Client Secret gerekmez.

Client ID ve oturum yalnızca kendi tarayıcında saklanır. Şarkı kontrolü için Spotify Premium gerekir.

## Yerelde çalıştırma

```bash
python -m http.server 5500 --bind 127.0.0.1
```

Sözler [LRCLIB](https://lrclib.net)'den gelir. Spotify ile bağlantılı resmî bir ürün değildir.
