# Nebula Tema Yardımcısı

**Türkçe** · [English](README.en.md)

Windows masaüstü için hafif, hareketli temalar; üstünde saat, tarih ve sistem göstergeleri. Masaüstü simgeleriniz yerinde kalır, temalar duvar kâğıdının yerine çizilir.

![Mercan Resifi](gorseller/mercan-resifi.jpg)

## İndir

En yeni sürüm **[Releases](../../releases/latest)** sayfasında:

- **`NebulaTemaYardimcisi-Kurulum-x.y.z.exe`**: Kurulum. Yeni sürümü kurarken **Güncelle** seçeneği çıkar, ayarlarınız korunur.
- **`NebulaTemaYardimcisi-Portable-x.y.z.zip`**: Kurulumsuz. Bir klasöre çıkarıp `NebulaTemaYardimcisi.exe` dosyasını açın; ayarlar aynı klasörde kalır.

Program imzasız olduğu için Windows ilk açılışta "Windows kişisel bilgisayarınızı korudu" uyarısı gösterebilir: **Ek bilgi > Yine de çalıştır**.

## Temalar

| | | |
|:-:|:-:|:-:|
| ![Nebula](gorseller/nebula.jpg) **Nebula** | ![Sonbahar](gorseller/sonbahar.jpg) **Sonbahar** | ![Sonbahar V2](gorseller/sonbahar-v2.jpg) **Sonbahar V2** |
| ![Sonbahar Köy](gorseller/sonbahar-koy.jpg) **Sonbahar Köy** | ![Kış Gecesi](gorseller/kis-gecesi.jpg) **Kış Gecesi** | ![Deniz Gün Batımı](gorseller/deniz-gun-batimi.jpg) **Deniz Gün Batımı** |
| ![Yağmurlu Pencere](gorseller/yagmurlu-pencere.jpg) **Yağmurlu Pencere** | ![Akvaryum](gorseller/akvaryum.jpg) **Akvaryum** | ![3D Akvaryum](gorseller/3d-akvaryum.jpg) **3D Akvaryum** |
| ![3D Uzay](gorseller/3d-uzay.jpg) **3D Uzay** | ![Mercan Resifi](gorseller/mercan-resifi.jpg) **Mercan Resifi** | |

**Windows Arka Planı** seçilirse Windows'un kendi duvar kâğıdı kalır, yalnız saat ve kutular eklenir.

## Saat ve göstergeler

![Saat ve kutular](gorseller/saat-ve-kutular-tr.jpg)

- Dijital veya analog saat, 5 saat görünümü ve 5 kutu görünümü (Cam, Sade çizgi, Neon, Yalnız yazı, Açık)
- Kutular: CPU, GPU (sıcaklık ve kullanım), RAM, VRAM, GPU fan, GPU güç, indirme / gönderme hızı, en çok indiren / gönderen program
- Kutuların satırı ve sırası ayarlanır; isteğe bağlı küçük grafik (son 1 dakika)
- Sıcaklık sınırı geçince CPU / GPU kutusu sarı ya da kırmızı olur
- Her monitör için ayrı göster / gizle ve köşe seçimi

## Diğer özellikler

- **3D temalar:** 3D Akvaryum, Mercan Resifi ve 3D Uzay için ışık, canlı türleri, sayı, yemleme, gezegenler gibi ayrı ayarlar
- **Uyarılar:** Ekran kartı, işlemci, disk, indirme veya seçtiğiniz bir program uzun bir işi bitirince haber verir (Windows bildirimi, ses, ekranda kalıcı not)
- **Kendiliğinden durma:** Masaüstü bir pencereyle kaplanınca, ekran kilitlenince veya ekran kartı başka bir işle doluyken tema durur ya da yavaşlar
- **Duraklatma:** Ayarlar penceresi, sistem tepsisi menüsü veya kısayol tuşu (varsayılan **Ctrl + Alt + P**)
- **Dil:** Türkçe ve İngilizce (Ayarlar sekmesinden; ilk açılışta Windows diline göre)

![Ayarlar penceresi](gorseller/ayarlar-tema-tr.jpg)

![3D Temalar ayarları](gorseller/ayarlar-3d-tr.jpg)

## Kullanım

- **Ayarlar:** Saatin yanındaki mavi-mor simgeye çift tıklayın ya da programı yeniden açın.
- **Çıkış:** Simgeye sağ tıklayıp **Çıkış**. Eski duvar kâğıdınız geri gelir.
- **Kaldırma:** Windows Ayarlar > Uygulamalar.

## CPU sıcaklığı (isteğe bağlı)

Aşağıdakilerden biri açıksa CPU sıcaklığı kendiliğinden görünür, yoksa CPU kullanımı gösterilir:

- **LibreHardwareMonitor:** Options > Remote Web Server > Run (port 8085)
- **HWiNFO:** Settings > Shared Memory Support

GPU sıcaklığı NVIDIA kartlarda doğrudan okunur.

## Gereksinimler

- Windows 10 veya 11 (64 bit)
- .NET Framework 4 (Windows'ta hazır gelir)
- OpenGL destekleyen bir ekran kartı

## Sürümler

Değişiklikler her sürümün [Releases](../../releases) notlarında.

---

© 2026 MKK54
