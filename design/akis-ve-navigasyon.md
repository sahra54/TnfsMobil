# Kullanıcı Akışı
```mermaid
flowchart TD
  A[Uygulamayı aç] --> B[Ana sayfa]
  B --> C[Dosya seç veya sürükle]
  C --> D{.tap veya .sna mı?}
  D -- Hayır --> E[Hata mesajı] --> C
  D -- Evet --> F{Giriş yapıldı mı?}
  F -- Hayır --> G[Giriş paneli]
  G -- Sonra --> B
  G -- Google ile devam et --> H{Giriş başarılı mı?}
  H -- Hayır --> G
  H -- Evet --> I[Dosyayı yükle]
  F -- Evet --> I
  I --> J[Vault'ta görüntüle]
```
# Ekran Geçiş Haritası
Ana sayfa, Bağlantı ve Vault tek bir kaydırılabilir sayfanın bölümleridir.
```mermaid
flowchart LR
  S[Tek sayfa]
  S -- Connect --> C[Connect bölümüne kaydır]
  S -- Vault --> V[Vault bölümüne kaydır]
  S -- Stats --> T[İstatistik bölümüne kaydır]
  S -- + / Dosya seç --> F[Sistem dosya seçici]
  S -- Sign in --> G[Giriş paneli]
  F -- Giriş yoksa --> G
  G -- Sonra --> S
  G -- Google ile devam et --> O[Google giriş ekranı] --> S
  S -- Copy --> P[Komutu kopyala, aynı ekranda kal]
```
