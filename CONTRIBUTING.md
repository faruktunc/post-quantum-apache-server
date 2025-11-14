# Katkıda Bulunma Rehberi

## Başlamadan Önce

Bu projede katkıda bulunmayı düşündüğünüz için teşekkür ederiz! Lütfen aşağıdaki adımları izleyin.

## Nasıl Katkıda Bulunabilirim?

### 1. Bug Raporlama

Bir hata bulduysanız:

1. **Kontrol et:** Hata zaten [Issues](../../issues) kısmında raporlanmış mı?
2. **Detay ver:**
   - Hata mesajının tam içeriği
   - Adımlar (nasıl tekrarlanacağı)
   - Beklenen vs. gerçek davranış
   - Sistem bilgisi (OS, OpenSSL versiyonu, vb.)

Örnek:
```
Başlık: ML-KEM-1024 ile Apache başlamıyor

Sistem: Ubuntu 24.04, ARM64, Raspberry Pi
OpenSSL: 3.5.4
Apache: 2.4.62

Adımlar:
1. ML-DSA-87 ile sertifika oluştur
2. ML-KEM-1024 ile Apache başlat
3. curl ile bağlan

Hata:
[error] OpenSSL error: ...
```

### 2. Feature İsteği

Yeni bir özellik öneriyorsanız:

1. Bir Issue oluştur, başlığında `[FEATURE]` kullan
2. Açıkla:
   - Özelliğin ne olduğu
   - Neden gerekli
   - Nasıl kullanılacağı
   - İlgili kaynaklar

### 3. Code Katkısı

#### Fork ve Clone

```bash
git clone https://github.com/YOUR_USERNAME/quantum-secure-web-server.git
cd quantum-secure-web-server
git remote add upstream https://github.com/ORIGINAL_OWNER/quantum-secure-web-server.git
```

#### Branch Oluştur

```bash
git checkout -b feature/your-feature-name
# veya
git checkout -b fix/bug-name
# veya
git checkout -b docs/improvement
```

#### Değişiklikleri Yap

- Kod yazarken proje stiline uyun
- Yorum ve dokumentasyon ekle
- Test yap (mümkünse)

#### Commit Et

```bash
git add .
git commit -m "Kısa açıkla ne yaptığın"
# İyi bir commit mesajı:
# - İmperatif cümle kullan ("Add feature" değil "Added feature")
# - 50 karakter sınırı
# - Detay gerekirse, boş satır + daha fazla açıklama
```

#### Push ve Pull Request

```bash
git push origin feature/your-feature-name
```

GitHub'da "Compare & pull request" butonunu tıkla ve açıkla.

## Kod Standartları

### Bash Script'leri

```bash
#!/bin/bash
set -euo pipefail

# Açıklamalar ekle
function install_openssl() {
    echo "Installing OpenSSL 3.5.4..."
    # Kodunuz
}

main() {
    install_openssl
}

main "$@"
```

### Python Script'leri

```python
#!/usr/bin/env python3
"""
Module açıklaması buraya
"""

import subprocess
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

def analyze_packets(pcap_file):
    """Fonksiyon açıklaması"""
    pass

if __name__ == '__main__':
    main()
```

### Dokumentasyon

- Markdown formatı kullan
- Türkçe ve İngilizce destekle
- Kod örnekleri ekle
- Keşke başında "TODO", "FIXME", "NOTE" kullan

## Test Etme

Değişiklik yaptıysanız test et:

```bash
# Sertifika oluşturma
./scripts/generate-certificate.sh

# Apache başlatma
./scripts/install-apache.sh

# Handshake analizi
python3 scripts/analyze-handshake.py

# Tekli paket test
tshark -r tests/test_results/mldsa65/mlkem768.pcap -Y "tls.handshake.type == 1 or tls.handshake.type == 2"
```

## Pull Request Checklist

PR göndermeden önce kontrol et:

- [ ] Branch güncel mi? (`git pull upstream main`)
- [ ] Test ettim ve çalışıyor mu?
- [ ] Yorum ve dokumentasyon ekledim mi?
- [ ] Commit mesajları açık mı?
- [ ] Gereksiz dosya/debug kodu ekledim mi? (hayır olmalı)
- [ ] `git diff` ile değişiklikleri kontrol ettim mi?

## Commit Mesajı Örnekleri

✅ İyi:
```
Add ML-KEM-1024 support for Apache configuration

- Update httpd-ssl.conf with new cipher suite
- Add test cases for ML-KEM-1024
- Update documentation
```

❌ Kötü:
```
fix bug
```

```
WIP: random changes
```

## Stil Rehberi

### Dosya Isimlendirmesi

- Küçük harfler ve tire kullan: `my-script.sh` (değil `MyScript.sh`)
- Anlamlı isimler: `generate-certificate.sh` (değil `script1.sh`)

### Yorum Yazma

```bash
# Tek satır yorum

# Çok satır yorum:
# Bu, açıklamayı gerektirir çünkü
# karmaşık bir işlem yapıyor
```

```python
"""Docstring formatı"""

def function():
    """Fonksiyonu açıkla"""
    pass
```

## Gidişat

1. **Issue Oluştur** veya mevcut bir Issue'ye yorum yap
2. **Eğer büyük değişiklikse** onay al (`@maintainer`)
3. **Fork, Branch, Commit, Push**
4. **Pull Request açın**
5. **Review'u bekle**
6. **Değişiklikleri talep edilirse yap**
7. **Merge!**

## Komünikasyon

- İlgili, saygılı ve yapıcı ol
- Farklı görüşleri hoş karşıla
- Sorular sormaktan korkma
- Diğer katkıcıların çalışmasını takdir et

## Lisans

Depoyu fork ettiğinde, tüm kodun MIT License altında olacağını kabul etmiş olursun.

## Sorular?

- GitHub Issues'de sor
- Forumda tartış
- E-posta gönder

---

**Teşekkürler! Çalışmanız proje için çok değerli.**

Happy Coding! 🚀
