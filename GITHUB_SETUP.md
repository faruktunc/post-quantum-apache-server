# GitHub'a Yükleme Rehberi

Bu dosya, lokal projemizi GitHub'a nasıl yükleyeceğini açıklamaktadır.

## Adım 1: GitHub'da Depo Oluştur

1. [github.com](https://github.com)'a git
2. Sağ üstteki "+" ikonuna tıkla
3. "New repository" seç
4. Doldur:
   - **Repository name**: `quantum-secure-web-server`
   - **Description**: "NIST Post-Quantum Cryptography-Enabled Web Server with HTTP/3 Support"
   - **Public/Private**: Public (açık kaynak)
   - **Initialize**: Boş bırak (zaten lokal repo var)

5. "Create repository" tıkla

## Adım 2: Remote Ekle ve Push Et

```bash
cd ~/Desktop/quantum-secure-web-server

# Remote ekle (YOUR_USERNAME'i değiştir)
git remote add origin https://github.com/YOUR_USERNAME/quantum-secure-web-server.git

# Main branch'e geçiş yap (opsiyonel ama önerilir)
git branch -M main

# Push et
git push -u origin main
```

## Adım 3: GitHub Repository Ayarları

### Topics Ekle
Settings → Topics kısmında ekle:
- `quantum-cryptography`
- `post-quantum`
- `ml-kem`
- `ml-dsa`
- `tls-1-3`
- `http3`
- `apache`
- `openssl`

### Description ve Badges

README.md başında şu şekilde güncelle:

```markdown
# Quantum-Secure Web Server

![OpenSSL](https://img.shields.io/badge/OpenSSL-3.5.4-green)
![Apache](https://img.shields.io/badge/Apache-2.4.62-blue)
![License](https://img.shields.io/badge/License-MIT-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Linux%20ARM64%2Fx86__64-orange)

Post-quantum cryptography with ML-KEM, ML-DSA, and HTTP/3 support.
```

## Adım 4: Issues Templates Oluştur

`.github/ISSUE_TEMPLATE/` klasörü oluştur:

```bash
mkdir -p .github/ISSUE_TEMPLATE
```

### Bug Report Template

`.github/ISSUE_TEMPLATE/bug_report.md`:

```markdown
---
name: Bug Report
about: Bir hata raporla
title: "[BUG] "
labels: bug
assignees: ''

---

**Sistem Bilgisi**
- OS: [örn. Ubuntu 24.04]
- Arch: [ARM64/x86_64]
- OpenSSL: [3.5.4]
- Apache: [2.4.62]

**Hata Tanımı**
Hatanın ne olduğunu açıkla.

**Adımlar**
1. Git...
2. Yap...
3. Gör...

**Beklenen Davranış**
Ne olması gerekiyordu?

**Ekran Görüntüsü**
Varsa ekle.

**Hatalar**
Tam error mesajı
```

### Feature Request Template

`.github/ISSUE_TEMPLATE/feature_request.md`:

```markdown
---
name: Feature Request
about: Yeni özellik öner
title: "[FEATURE] "
labels: enhancement
assignees: ''

---

**Problem**
Bu özellik hangi sorunu çözer?

**Çözüm**
Nasıl çözülmeli?

**Alternatifler**
Başka seçenekler var mı?

**Context**
Ek bilgi
```

## Adım 5: GitHub Actions (CI/CD) Opsiyonel

`.github/workflows/ci.yml`:

```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Syntax Check
        run: |
          bash -n scripts/*.sh
```

## Adım 6: Branch Protection (Opsiyonel)

Settings → Branches → Add rule:
- Branch name pattern: `main`
- ✓ Require a pull request before merging
- ✓ Require status checks to pass
- ✓ Dismiss stale pull request approvals

## Adım 7: Collaborators (Opsiyonel)

Settings → Collaborators → Add people

## Sonraki Adımlar

1. **README'yi Kontrol Et**
   ```bash
   cd ~/Desktop/quantum-secure-web-server
   cat README.md  # Linkler doğru mu?
   ```

2. **Local Değişiklikleri Push Et**
   ```bash
   git add .
   git commit -m "Add GitHub setup documentation"
   git push origin main
   ```

3. **Release Oluştur** (opsiyonel)
   ```bash
   git tag -a v1.0.0 -m "Initial Release"
   git push origin v1.0.0
   ```

4. **Discussions Aç** (GitHub'da)
   - Settings → Discussions → Enable discussions

5. **Wiki Ekle** (opsiyonel)
   - Depo sayfasında "Wiki" tab'ı aktif yap
   - Kurulum adımlarını buraya ekle

## GitHub Desktop (GUI Kullanıcılar İçin)

```bash
# GitHub Desktop'ta aç
git clone https://github.com/YOUR_USERNAME/quantum-secure-web-server.git
```

veya:
1. GitHub Desktop'u aç
2. File → Clone Repository
3. URL'e yapıştır: `https://github.com/YOUR_USERNAME/quantum-secure-web-server.git`

## SSH (Önerilir)

Parola girmemek için SSH kurulumu:

```bash
# SSH key oluştur (varsa skip)
ssh-keygen -t ed25519 -C "your_email@example.com"

# GitHub'a ekle: Settings → SSH and GPG keys

# Remote'ü güncelle
git remote set-url origin git@github.com:YOUR_USERNAME/quantum-secure-web-server.git

# Test et
ssh -T git@github.com
```

## Linkler

- GitHub Docs: https://docs.github.com
- Git Cheatsheet: https://education.github.com/git-cheat-sheet-education.pdf
- Markdown Guide: https://www.markdownguide.org

## İlk Günde Yapılması Gerekenler

- [ ] Repository oluşturdun
- [ ] Lokal kodu push ettim
- [ ] Topics ekledim
- [ ] README kontrol ettim
- [ ] Linkleri test ettim
- [ ] Issues template'leri ekledim
- [ ] First release etiketini oluşturdum (opsiyonel)

## Sorunlar?

1. **"fatal: 'origin' does not appear to be a 'git' repository"**
   ```bash
   git remote -v  # Kontrol et
   git remote add origin https://github.com/YOUR_USERNAME/quantum-secure-web-server.git
   ```

2. **"Permission denied (publickey)"**
   SSH key kurulumu yap (SSH bölümüne bak)

3. **Branch mismatch**
   ```bash
   git branch -M main
   git push -u origin main
   ```

---

**Tebrikler! Projeniz artık GitHub'da!** 🎉

Şimdi:
- Yıldız beklediğiniz insanlarla paylaş
- Feedback topla
- Katkıları bekle
- Community oluştur

Happy open sourcing! 🚀
