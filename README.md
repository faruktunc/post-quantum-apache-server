# Kuantum-Dayanıklı Web Sunucusu (Quantum-Secure Web Server)

Kuantum işlemcilerin tehdidi altında mevcut kriptografik sistemleri korumak amacıyla geliştirilen, NIST standartı kuantum-dayanıklı algoritmaları (ML-KEM, ML-DSA, SLH-DSA) destekleyen HTTP/3 uyumlu web sunucusu.

**Diller / Languages:** 🇹🇷 Türkçe | 🇬🇧 English

## Özet

Bu proje, kuantum-dayanıklı kriptografik algoritmaları kullanan modern bir web sunucusu mimarısini göstermektedir. Apache 2.4.62 + OpenSSL 3.5.4 + Caddy reverse proxy kombinasyonu ile TLS 1.3 ve HTTP/3 protokollerini desteklemektedir.

## Temel Özellikler

✅ **NIST Standardı Kuantum-Dayanıklı Algoritmalar:**
- **ML-KEM** (Module-Lattice-Based Key-Encapsulation Mechanism) - Anahtar Değişimi
  - ML-KEM-512 (128-bit NIST Level 1)
  - ML-KEM-768 (192-bit NIST Level 3)
  - ML-KEM-1024 (256-bit NIST Level 5)

- **ML-DSA** (Module-Lattice-Based Digital Signature Algorithm) - Dijital İmza
  - ML-DSA-44 (128-bit NIST Level 1)
  - ML-DSA-65 (192-bit NIST Level 3)
  - ML-DSA-87 (256-bit NIST Level 5)

- **SLH-DSA** (Stateless Hash-Based Digital Signature Algorithm)
  - SHA2 ve SHAKE tabanlı varyantlar
  - 128-bit, 192-bit, 256-bit güvenlik seviyeleri

✅ **Modern Web Protokolleri:**
- TLS 1.3 ile güvenli iletişim
- HTTP/3 (QUIC) desteği
- Hybrid anahtar değişim (X25519 + ML-KEM)

✅ **Performans Metrikleri:**
- TLS Handshake Gecikmesi: 8.89 - 16.38 ms
- Ortalama Paket Boyutu: 428 - 558 byte
- Toplam Veri Yükü: 10 - 19 kB

✅ **Uyumlu Platformlar:**
- Raspberry Pi (ARM64)
- Linux x86_64
- macOS (teorik olarak)

## Sistem Mimarisi

```
┌─────────────┐
│   İstemci   │
│ (HTTP/3)    │
└──────┬──────┘
       │
       │ QUIC/TLS 1.3 + ML-KEM-768 + ML-DSA-65
       │
   ┌───▼────────────┐
   │ Caddy Proxy    │
   │ (Port 3443)    │
   │ HTTP/3 QUIC    │
   └───┬────────────┘
       │
       │ TLS 1.3 + ML-KEM-768 + ML-DSA-65
       │
   ┌───▼──────────────┐
   │ Apache 2.4.62    │
   │ (Port 8443)      │
   │ OpenSSL 3.5.4    │
   └──────────────────┘
         ▼
   Post-Quantum
   Cryptography
```

## Kurulum

### Gereksinimler

- OpenSSL 3.5.4 (post-quantum desteği ile)
- Apache 2.4.62
- Caddy v2.6.2
- Linux (Ubuntu 24.04 önerilir)
- ARM64 veya x86_64 işlemci

### Adım Adım Kurulum

#### 1. OpenSSL 3.5.4 Derleme

```bash
cd ~/Desktop
wget https://www.openssl.org/source/openssl-3.5.4.tar.gz
tar xzf openssl-3.5.4.tar.gz
cd openssl-3.5.4

./Configure \
  --prefix=/home/samet/Desktop/openssl-3.5.4/install \
  enable-fips

make -j4
make install
```

#### 2. Apache 2.4.62 Derleme

```bash
cd ~/Desktop
wget https://archive.apache.org/dist/httpd/httpd-2.4.62.tar.gz
tar xzf httpd-2.4.62.tar.gz

wget https://archive.apache.org/dist/apr/apr-1.7.4.tar.gz
wget https://archive.apache.org/dist/apr/apr-util-1.6.3.tar.gz
tar xzf apr-1.7.4.tar.gz
tar xzf apr-util-1.6.3.tar.gz

cd httpd-2.4.62
./configure \
  --prefix=/home/samet/apache-custom \
  --with-apr=/home/samet/Desktop/apr-1.7.4 \
  --with-apr-util=/home/samet/Desktop/apr-util-1.6.3 \
  --with-openssl=/home/samet/Desktop/openssl-3.5.4/install \
  --enable-ssl \
  --enable-mod-ssl \
  --enable-mods-shared=ssl

make -j4
make install
```

#### 3. ML-DSA-65 Sertifikası Oluşturma

```bash
/home/samet/Desktop/openssl-3.5.4/apps/openssl genpkey \
  -algorithm ML-DSA-65 \
  -out /home/samet/apache-custom/conf/postquantum.key

/home/samet/Desktop/openssl-3.5.4/apps/openssl req -new -x509 \
  -key /home/samet/apache-custom/conf/postquantum.key \
  -out /home/samet/apache-custom/conf/postquantum.crt \
  -days 365 \
  -subj "/C=TR/ST=Istanbul/L=Istanbul/O=PostQuantum/CN=localhost-pq"
```

#### 4. Apache Yapılandırması

`/home/samet/apache-custom/conf/extra/httpd-ssl.conf` dosyasını düzenleyin:

```apache
SSLCertificateFile "/home/samet/apache-custom/conf/postquantum.crt"
SSLCertificateKeyFile "/home/samet/apache-custom/conf/postquantum.key"
SSLEngine on
SSLProtocol all -SSLv3
SSLCipherSuite HIGH:!aNULL:!MD5
SSLSessionCache none
```

#### 5. Caddy Reverse Proxy Yapılandırması

`Caddyfile` oluşturun:

```
{
    admin 127.0.0.1:2020
    http_port 3000
    https_port 3443
}

:3000 {
    redir / https://localhost:3443{uri} permanent
}

:3443 {
    reverse_proxy localhost:8443
}
```

Caddy'yi başlatın:
```bash
caddy run
```

## Kullanım

### Apache Başlatma

```bash
source /home/samet/apache-custom/bin/envvars
/home/samet/apache-custom/bin/apachectl start
```

### Test Etme

```bash
# curl ile HTTPS test
curl -k -v https://localhost:8443/

# OpenSSL s_client ile TLS handshake test
/home/samet/Desktop/openssl-3.5.4/apps/openssl s_client \
  -connect localhost:8443 \
  -groups ML-KEM-768
```

### Wireshark ile Paket Analizi

```bash
# TLS trafiğini yakalayın
sudo tcpdump -i lo -w capture.pcap 'tcp port 8443'

# Wireshark'ta capture.pcap dosyasını açın
wireshark capture.pcap
```

## Performans Metrikleri

### TLS Handshake Gecikmesi

| ML-DSA | ML-KEM | Gecikme (ms) |
|--------|--------|-------------|
| ML-DSA-44 | ML-KEM-512 | 16.38 |
| ML-DSA-44 | ML-KEM-768 | 11.08 |
| ML-DSA-44 | ML-KEM-1024 | 13.50 |
| ML-DSA-65 | ML-KEM-512 | 14.14 |
| **ML-DSA-65** | **ML-KEM-768** | **8.89** ⭐ |
| ML-DSA-65 | ML-KEM-1024 | 14.05 |
| ML-DSA-87 | ML-KEM-512 | 11.34 |
| ML-DSA-87 | ML-KEM-768 | 14.04 |
| ML-DSA-87 | ML-KEM-1024 | 14.30 |

### Paket Boyutları

| ML-DSA | ML-KEM | Paket Sayısı | Toplam Boyut | Ort. Paket Boyutu |
|--------|--------|-------------|-------------|------------------|
| ML-DSA-44 | ML-KEM-512 | 21 | 10 kB | 508.81 byte |
| ML-DSA-65 | ML-KEM-768 | 34 | 14 kB | 433.74 byte |
| ML-DSA-87 | ML-KEM-1024 | 39 | 19 kB | 491.21 byte |

## Depo Yapısı

```
quantum-secure-web-server/
├── README.md                          # Bu dosya
├── LICENSE                            # MIT License
├── .gitignore
├── docs/
│   ├── INSTALLATION.md               # Detaylı kurulum rehberi
│   ├── ARCHITECTURE.md               # Sistem mimarisi
│   ├── PERFORMANCE.md                # Performans analizi
│   └── sonuc_raporu.md              # Proje sonuç raporu
├── config/
│   ├── Caddyfile                     # Caddy HTTP/3 yapılandırması
│   ├── httpd-ssl.conf               # Apache SSL yapılandırması
│   └── openssl-mlkem768.conf        # OpenSSL post-quantum yapılandırması
├── scripts/
│   ├── install-openssl.sh           # OpenSSL 3.5.4 kurulum script'i
│   ├── install-apache.sh            # Apache 2.4.62 kurulum script'i
│   ├── generate-certificate.sh      # ML-DSA sertifika oluşturma
│   └── analyze-handshake.py         # TLS handshake analiz aracı
├── tests/
│   ├── test_results/                # PCAP test dosyaları
│   │   ├── mldsa44/
│   │   ├── mldsa65/
│   │   └── mldsa87/
│   └── test-handshake.sh           # Test script'i
└── docs-extra/
    ├── apache-postquantum-keyexchange-protocols.txt
    ├── mlkem-apache-setup.txt
    ├── openssl-postquantum-setup.txt
    ├── tls-handshake-latency-analysis.txt
    └── mlkem768-pure-analysis.txt
```

## Dosya Açıklamaları

### Konfigürasyon Dosyaları

- **Caddyfile**: Caddy v2.6.2 HTTP/3 (QUIC) reverse proxy yapılandırması
  - Port 3000: HTTP trafiğini HTTPS'ye yönlendir
  - Port 3443: HTTPS/HTTP/3 (QUIC) ile TLS 1.3 sunumu

- **httpd-ssl.conf**: Apache TLS 1.3 yapılandırması
  - Post-quantum sertifika ve anahtar dosyaları
  - SSL protokol ve cipher suite ayarları

- **openssl-mlkem768.conf**: OpenSSL ML-KEM-768 spesifik yapılandırması

### Kurulum Script'leri

- **install-openssl.sh**: OpenSSL 3.5.4'ü derleyip kurar
- **install-apache.sh**: Apache 2.4.62'yi derleyip kurar (özel OpenSSL ile)
- **generate-certificate.sh**: ML-DSA-65 sertifikası otomatik oluşturur

### Test Dosyaları

- **test_results/**: 9 ayrı PCAP dosyası (3 ML-DSA × 3 ML-KEM kombinasyonu)
- **tls-handshake-latency-analysis.txt**: Detaylı performans analizi

## NIST Standardları

Projede kullanılan algoritmalar NIST tarafından standardlaştırılmıştır:

| Algoritma | NIST Standardı | Yayın Tarihi |
|-----------|---------------|-------------|
| ML-KEM-768 | FIPS 203 | Ağustos 2024 |
| ML-DSA-65 | FIPS 204 | Ağustos 2024 |
| SLH-DSA | FIPS 205 | Ağustos 2024 |

Tüm algoritmalar kuantum bilgisayarlardan korunma ve ileri uyumluluğu sağlamak için lattice-based veya hash-based yapılara dayanmaktadır.

## Sınırlamalar ve Bilinen Sorunlar

1. **Tarayıcı Desteği**: Modern web tarayıcıları henüz kuantum-dayanıklı OpenSSL desteği için native uyumluluk sunmamaktadır. Curl gibi komut satırı araçları kullanılmıştır.

2. **Pure Post-Quantum**: Sistem şu anda hybrid anahtar değişim (X25519 + ML-KEM) kullanmaktadır. Saf post-quantum mod Apache 2.4.62'nin sınırlamaları nedeniyle kullanılmamıştır.

3. **Platform Desteği**: Birincil olarak Raspberry Pi (ARM64) ve Linux x86_64 için test edilmiştir.

## Gelecek Çalışmalar

- [ ] Tarayıcı entegrasyonu (Chromium/Firefox post-quantum desteği)
- [ ] Performance optimizasyonları
- [ ] Pure post-quantum mod implementasyonu
- [ ] Docker konteynerization
- [ ] Kubernetes deployment manifest'leri
- [ ] Comprehensive benchmarking toolkit

## Lisans

MIT License - Detaylar için LICENSE dosyasına bakınız

## Katkıda Bulunma

Bu proje açık kaynak olup, katkılar memnuniyetle karşılanır. Lütfen:

1. Depoyu fork edin
2. Feature branch'i oluşturun (`git checkout -b feature/amazing-feature`)
3. Değişiklikleri commit edin (`git commit -m 'Add amazing feature'`)
4. Branch'i push edin (`git push origin feature/amazing-feature`)
5. Pull Request oluşturun

## Sorun Raporlama

Hata bulduysanız, lütfen [Issues](../../issues) bölümünde rapor edin.

## Referanslar

- [NIST Post-Quantum Cryptography Standardization](https://csrc.nist.gov/projects/post-quantum-cryptography/post-quantum-cryptography-standardization)
- [OpenSSL 3.5.4 Documentation](https://www.openssl.org/docs/manmaster/)
- [Apache httpd 2.4 Documentation](https://httpd.apache.org/docs/2.4/)
- [Caddy Documentation](https://caddyserver.com/docs/)
- [HTTP/3 RFC 9114](https://tools.ietf.org/html/rfc9114)
- [TLS 1.3 RFC 8446](https://tools.ietf.org/html/rfc8446)

## İletişim

Sorularınız için GitHub Issues veya aşağıdaki kanallarda iletişime geçebilirsiniz.

## Projede Kullanılan Teknolojiler

![OpenSSL](https://img.shields.io/badge/OpenSSL-3.5.4-green)
![Apache](https://img.shields.io/badge/Apache-2.4.62-blue)
![Caddy](https://img.shields.io/badge/Caddy-2.6.2-orange)
![Protocol](https://img.shields.io/badge/Protocol-TLS%201.3-brightgreen)
![HTTP](https://img.shields.io/badge/HTTP-3-blueviolet)
![Linux](https://img.shields.io/badge/Linux-ARM64%2Fx86__64-red)

---

**Son Güncelleme:** Kasım 2025

**Proje Durumu:** ✅ Tamamlanmış - Aktif Bakım Altında
