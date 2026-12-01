# IK4RUS

Tarayıcıda çalışan kişisel bir site denemesi. Açılış sayfasındaki portala tıklanınca geçiş animasyonu başlar ve ziyaretçi ana sayfaya yönlendirilir.

## Yerelde açma

[`index.html`](index.html) dosyasını doğrudan tarayıcıda açın. HTTP üzerinden önizlemek için depo kökünde aşağıdaki komutu çalıştırın ve `http://localhost:8000` adresini açın.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

## Dosyalar

- [`index.html`](index.html) portal ekranı, [`home.html`](home.html) geçişin hedefidir.
- [`style.css`](style.css) sayfa stillerini, [`script.js`](script.js) animasyonu ve yönlendirmeyi içerir.
- [`assets/`](assets/) site görsellerini içerir.

Yerel önizlemede ayrı bir paket kurulumu veya derleme adımı gerekmez.
