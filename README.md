# Our Little Home

Eda ve Yusuf'un ortak ev alışverişi / fikir arşivi. Krem, bej ve kahve tonlarında; mobil uyumlu, Supabase destekli başlangıç projesi.

## Özellikler
- Yalnızca `household_members` tablosuna eklenen iki hesap erişebilir.
- 7 kategori: Salon, Oturma Odası, Yatak Odası, Banyo, Beyaz Eşyalar, TV, Ivır Zıvır.
- Ürün fotoğrafı, adı, marka/model, fiyat, bağlantı, özellikler ve ilk not.
- Ürün düzenleme/silme ve alındı durumunu işaretleme.
- Ürün detayında iki kişinin ortak not alanı.
- Ürün arama.

## Kurulum (bir kez yapılır)
1. Supabase'de yeni bir proje oluşturun.
2. Project Settings > API bölümünden **Project URL** ve **anon/public key** değerlerini alın.
3. `config.js` dosyasındaki `SUPABASE_PROJECT_URL` ve `SUPABASE_ANON_KEY` alanlarını bunlarla değiştirin. `service_role` anahtarını asla tarayıcıya koymayın.
4. Supabase > SQL Editor bölümünde `supabase/schema.sql` dosyasının tamamını çalıştırın.
5. Supabase > Authentication > Providers bölümünde Email sağlayıcısını açık tutun. Authentication > Settings bölümünde public sign-up / kullanıcı kaydını kapatın.
6. Authentication > Users bölümünden sadece Eda ve Yusuf için iki kullanıcı oluşturun (invite veya admin tarafından oluşturma).
7. Authentication > Users listesinden bu iki kullanıcının UUID değerlerini alın. SQL Editor'de dosyanın sonundaki örnek INSERT'i gerçek UUID ve isimlerle düzenleyip çalıştırın.
8. `index.html`, `styles.css`, `app.js`, `config.js` dosyalarını bir statik site sunucusuna yükleyin (ör. Netlify, Vercel veya GitHub Pages). HTTPS kullanın.

## Güvenlik notları
- Veritabanı RLS politikaları sadece `household_members` tablosunda kayıtlı oturum açmış hesaplara izin verir.
- Supabase Auth'ta kullanıcı kaydı kapalı olmalı; iki hesap yönetici tarafından oluşturulmalı.
- Fotoğraf bucket'ı private olarak tanımlıdır. Ürün fotoğrafları yükleme sırasında imzalı URL ile gösterilir. Uzun vadeli kullanımda signed URL süresini yenileyen bir görüntüleme akışı eklenmesi önerilir.
- Bu paket canlıya alınmış bir site değildir; Supabase bilgileri ve yayınlama adımı tamamlanınca çalışır.

## Yerelde önizleme
Klasörde terminal açıp `python -m http.server 8000` komutunu çalıştırın ve `http://localhost:8000` adresini açın. Giriş ve veritabanı özellikleri için Supabase kurulumu gerekir.
