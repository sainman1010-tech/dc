# Tasarım Sistemi: Dijital Atölye Dokümantasyonu

Bu tasarım sistemi, topluluk odaklı etkileşimi yüksek uçlu bir editoryal deneyime dönüştürmek için tasarlanmıştır. Standart "kutu-içinde-kutu" düzenlerinden kaçınarak, derinlik, tonal katmanlama ve asimetrik dengeyi ön plana çıkarır.

## 1. Yaratıcı Kuzey Yıldızı: "Atmosferik Bağlantı" (Atmospheric Connection)

Bu sistemin temel felsefesi, dijital bir alanı sadece bir araç değil, bir "mekan" olarak hissettirmektir. Standart bir arayüz yerine, derinlikli bir gece manzarasını andıran, unsurların birbirinin üzerine bindiği ve ışığın (blurple) karanlığın içinden doğal bir şekilde sızdığı bir yapı hedeflenir.

**Editoryal Yaklaşım:**
*   **Asimetri:** Sunucu listesi ve kanal yapısı gibi dikey alanlar, katı bir ızgara yerine değişken yükseklikler ve boşluklarla (Spacing Scale) nefes almalıdır.
*   **Hiyerarşi:** Önem derecesi, kalın çizgilerle değil, `surface-container` tonları arasındaki geçişlerle belirlenir.

## 2. Renk Stratejisi ve Tonalite

Renk paleti, statik bir karanlık yerine yaşayan bir derinlik sunar.

*   **Birincil Akcent:** `#5865F2` (Blurple), sistemin enerji kaynağıdır. Sadece kritik aksiyonlarda (`primary_container`) ve aktif durumlarda kullanılmalıdır.
*   **"Çizgisiz Tasarım" (No-Line Rule):** Bölümleri ayırmak için asla 1px katı kenarlık kullanmayın. Alanlar arasındaki sınır, `surface-container-low` ile `surface-container-high` arasındaki ton farkıyla belirlenir.
*   **Cam ve Gradyan Kuralı:** Yüzen panellerde (örn. kullanıcı profil kartları) `surface` renkleri düşük opaklık ve `backdrop-blur` (arka plan bulanıklığı) ile kullanılmalıdır. Ana butonlarda `primary` tondan `primary_container` tonuna yumuşak geçişler (gradient) ekleyerek dijital bir "ruh" yaratın.

## 3. Tipografi Hiyerarşisi

Tipografi, bir arayüzden ziyade modern bir dergi hissi vermelidir.

*   **Ekran ve Başlıklar (Display & Headline):** `beVietnamPro` yazı tipi, geniş harf aralıkları ve cesur ağırlıklarla otorite kurar. Topluluk isimleri ve büyük başlıklar için bu ölçeği kullanın.
*   **Gövde ve Etiketler (Body & Label):** `inter` yazı tipi, maksimum okunabilirlik için seçilmiştir. Sohbet mesajlarında `body-md` (0.875rem), ikincil bilgilerde `label-sm` (0.6875rem) tercih edilmelidir.
*   **Karakter:** Metinler samimi fakat profesyonel bir tonda, Türkçe dil kurallarına ve tipografik estetiğe (doğru tırnak işaretleri, harf boşlukları) uygun şekilde yerleştirilmelidir.

## 4. Derinlik ve Katmanlama (Elevation)

Geleneksel gölgeler yerine **Tonal Katmanlama** kullanılır.

*   **Katmanlama İlkesi:** UI, üst üste binmiş mat cam yüzeyler gibi düşünülmelidir. 
    *   *En Alt Katman:* `surface-container-lowest` (Ana arka plan).
    *   *Orta Katman:* `surface-container-low` (Kanal listesi yan menüsü).
    *   *Üst Katman:* `surface-container-high` (Sohbet alanı).
*   **Ambiance Gölgeleri:** Yüzen öğeler için `on_surface` renginin %4-%8 opaklığında, geniş yayılımlı (blur > 20px) gölgeler kullanın.
*   **Hayalet Kenarlık (Ghost Border):** Erişilebilirlik için sınır gerekirse, `outline-variant` token'ını %15 opaklıkta kullanın. Asla tam opak kenarlık kullanmayın.

## 5. Bileşenler

### Butonlar
*   **Birincil (Primary):** `primary_container` dolgusu, beyaz metin. Köşeler `md` (0.75rem) yuvarlatılmış. Hafif bir `surface_tint` ışıltısı eklenebilir.
*   **İkincil (Secondary):** `surface_container_highest` üzerinde `on_surface` metin. Hover durumunda `surface_bright` tonuna geçiş.

### Mesaj Alanı ve Sohbet Bubbles
*   **Sohbet Akışı:** Ayırıcı çizgi kullanılmaz. Mesajlar arasındaki mesafe `spacing-2` veya `spacing-3` ile sağlanır.
*   **Hover State:** Bir mesajın üzerine gelindiğinde arka plan `surface_container_low` tonuna yumuşak bir geçiş yapar.
*   **Giriş Alanı (Input):** `surface_container_lowest` renginde, hafifçe içe basık (recessed) bir görünüm. `outline-variant` ile hayalet kenarlık.

### Kullanıcı Durum Göstergeleri
*   **Online:** `primary` (vibrant blue/green tonu).
*   **Idle/DND/Offline:** Tonal kontrastı koruyarak, dairesel formlar yerine modern "squircle" veya minimalist halka formları.

### Listeler ve Yan Menüler
*   **Sunucu Listesi:** En solda, `surface_container_lowest` üzerinde yüzen dairesel ikonlar.
*   **Aktif Durum:** Aktif kanal veya sunucu, `primary_container` renginde dikey bir "hap" (pill) gösterge ile işaretlenir.

## 6. Yapılması Gerekenler ve Kaçınılması Gerekenler (Do's & Don'ts)

**Yapın:**
*   Hiyerarşiyi vurgulamak için beyaz boşlukları (Negative Space) cömertçe kullanın.
*   Etkileşimlerde (hover, active) mikro-animasyonlar ve yumuşak geçişler (200ms easing) ekleyin.
*   Görsel derinlik için `surface-container` hiyerarşisine sadık kalın.

**Kaçının:**
*   Panelleri birbirinden ayırmak için sert, yüksek kontrastlı çizgiler kullanmayın.
*   Saf siyah (#000000) kullanmayın; bunun yerine sistemin sunduğu `surface` tonlarını kullanın.
*   Bileşen köşelerini tamamen keskin (0px) bırakmayın; en az `sm` (0.25rem) yuvarlatma uygulayın.

Bu tasarım sistemi, Discord'un tanıdık yapısını alır ve onu bir "Premium Topluluk Deneyimi"ne dönüştürür. Her piksel kasten yerleştirilmeli ve her renk geçişi bir derinlik hikayesi anlatmalıdır.