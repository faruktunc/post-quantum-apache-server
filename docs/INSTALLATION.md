# Detaylı Kurulum Rehberi

## İçindekiler
1. [Sistem Gereksinimleri](#sistem-gereksinimleri)
2. [OpenSSL 3.5.4 Kurulumu](#openssl-354-kurulumu)
3. [Apache 2.4.62 Kurulumu](#apache-2462-kurulumu)
4. [Sertifika Oluşturma](#sertifika-oluşturma)
5. [Caddy Kurulumu](#caddy-kurulumu)
6. [Test ve Doğrulama](#test-ve-doğrulama)

## Sistem Gereksinimleri

### Hardware
- Raspberry Pi 3B+ veya üstü (ARM64) VEYA x86_64 işlemci
- Minimum 2GB RAM
- Minimum 5GB boş disk alanı

### Software
- Ubuntu 24.04 LTS (önerilir)
- gcc/g++ compiler
- build-essential paketi
- libpcre3-dev
- libssl-dev
- pkg-config

### Kurulum Komutları
```bash
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    gcc \
    g++ \
    make \
    wget \
    curl \
    libpcre3-dev \
    pkg-config \
    ca-certificates
```

## OpenSSL 3.5.4 Kurulumu

### Adım 1: Kaynak Kodu İndir

```bash
cd ~/Desktop
wget https://www.openssl.org/source/openssl-3.5.4.tar.gz
tar xzf openssl-3.5.4.tar.gz
cd openssl-3.5.4
```

### Adım 2: Configure Et

OpenSSL 3.5.4, NIST post-quantum algoritmaları (ML-KEM, ML-DSA, SLH-DSA) zaten içermektedir.

```bash
./Configure \
    --prefix=/home/samet/Desktop/openssl-3.5.4/install \
    --openssldir=/home/samet/Desktop/openssl-3.5.4/install/ssl \
    enable-fips \
    enable-shared \
    linux-aarch64  # ARM64 için; x86_64 için "linux-x86_64" kullanın
```

### Adım 3: Derle ve Kur

```bash
make -j4
make install
```

### Adım 4: Doğrula

```bash
/home/samet/Desktop/openssl-3.5.4/install/bin/openssl version
# Çıktı: OpenSSL 3.5.4 30 Sep 2025

# Post-quantum algoritmaları kontrol et
/home/samet/Desktop/openssl-3.5.4/install/bin/openssl list -public-key-algorithms | grep -i "ml-kem\|ml-dsa"
```

## Apache 2.4.62 Kurulumu

### Adım 1: Bağımlılıkları İndir

```bash
cd ~/Desktop
wget https://archive.apache.org/dist/apr/apr-1.7.4.tar.gz
wget https://archive.apache.org/dist/apr/apr-util-1.6.3.tar.gz
wget https://archive.apache.org/dist/httpd/httpd-2.4.62.tar.gz

tar xzf apr-1.7.4.tar.gz
tar xzf apr-util-1.6.3.tar.gz
tar xzf httpd-2.4.62.tar.gz
```

### Adım 2: APR Kurulumu

```bash
cd apr-1.7.4
./configure --prefix=/home/samet/Desktop/apr-1.7.4
make -j4
make install
```

### Adım 3: APR-Util Kurulumu

```bash
cd ../apr-util-1.6.3
./configure --prefix=/home/samet/Desktop/apr-util-1.6.3 \
    --with-apr=/home/samet/Desktop/apr-1.7.4
make -j4
make install
```

### Adım 4: Apache Derleme

```bash
cd ../httpd-2.4.62
./configure \
    --prefix=/home/samet/apache-custom \
    --with-apr=/home/samet/Desktop/apr-1.7.4 \
    --with-apr-util=/home/samet/Desktop/apr-util-1.6.3 \
    --with-openssl=/home/samet/Desktop/openssl-3.5.4/install \
    --enable-ssl \
    --enable-mod-ssl \
    --enable-mods-shared=ssl \
    --enable-http2 \
    --enable-rewrite \
    --enable-headers

make -j4
make install
```

### Adım 5: Doğrula

```bash
/home/samet/apache-custom/bin/httpd -v
# Çıktı: Server version: Apache/2.4.62 (Unix)

# OpenSSL bağlantısını kontrol et
ldd /home/samet/apache-custom/modules/mod_ssl.so | grep libssl
```

## Sertifika Oluşturma

### Adım 1: ML-DSA-65 Private Key Oluştur

```bash
/home/samet/Desktop/openssl-3.5.4/install/bin/openssl genpkey \
    -algorithm ML-DSA-65 \
    -out /home/samet/apache-custom/conf/postquantum.key
```

### Adım 2: Self-Signed Sertifika Oluştur

```bash
/home/samet/Desktop/openssl-3.5.4/install/bin/openssl req \
    -new -x509 \
    -key /home/samet/apache-custom/conf/postquantum.key \
    -out /home/samet/apache-custom/conf/postquantum.crt \
    -days 365 \
    -subj "/C=TR/ST=Istanbul/L=Istanbul/O=PostQuantum/CN=localhost-pq"
```

### Adım 3: Sertifika Detaylarını Doğrula

```bash
/home/samet/Desktop/openssl-3.5.4/install/bin/openssl x509 \
    -in /home/samet/apache-custom/conf/postquantum.crt \
    -noout -text | grep -E "Subject:|Issuer:|Algorithm|Public Key"
```

### Adım 4: Apache Yapılandırmasını Güncelle

`/home/samet/apache-custom/conf/extra/httpd-ssl.conf` dosyasını düzenle:

```apache
# Post-Quantum Sertifika Dosyaları
SSLCertificateFile "/home/samet/apache-custom/conf/postquantum.crt"
SSLCertificateKeyFile "/home/samet/apache-custom/conf/postquantum.key"

# TLS 1.3 Ayarları
SSLProtocol TLSv1.3
SSLCipherSuite TLS_AES_256_GCM_SHA384
SSLHonorCipherOrder on

# Session Cache
SSLSessionCache none
SSLSessionTimeout 300
```

## Caddy Kurulumu

### Adım 1: Caddy İndir

```bash
cd ~/Desktop
wget https://github.com/caddyserver/caddy/releases/download/v2.6.2/caddy_2.6.2_linux_arm64.tar.gz
# x86_64 için: caddy_2.6.2_linux_amd64.tar.gz

tar xzf caddy_2.6.2_linux_arm64.tar.gz
```

### Adım 2: Caddyfile Oluştur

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

### Adım 3: Caddy Başlat

```bash
./caddy run -config Caddyfile
```

## Test ve Doğrulama

### Test 1: Apache SSL Kontrolü

```bash
source /home/samet/apache-custom/bin/envvars
/home/samet/apache-custom/bin/apachectl start

# Konfigürasyon test et
/home/samet/apache-custom/bin/apachectl configtest
# Çıktı: Syntax OK
```

### Test 2: TLS Handshake Test

```bash
/home/samet/Desktop/openssl-3.5.4/install/bin/openssl s_client \
    -connect localhost:8443 \
    -groups ML-KEM-768
```

### Test 3: curl ile HTTPS Test

```bash
curl -k -v https://localhost:8443/

# Çıktı örneği:
# * SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384
# * subject: C=TR; ST=Istanbul; L=Istanbul; O=PostQuantum; CN=localhost-pq
# * Certificate level 0: Public key type ML-DSA-65, signed using ML-DSA-65
```

### Test 4: Paket Yakalama (Wireshark)

```bash
# Terminal 1: Paket yakala
sudo tcpdump -i lo -w handshake.pcap 'tcp port 8443'

# Terminal 2: curl ile bağlan
curl -k https://localhost:8443/

# Wireshark'ta aç
wireshark handshake.pcap
```

### Test 5: HTTP/3 Test (Caddy)

```bash
# Caddy bağlanabilir mi?
curl -k -v https://localhost:3443/

# HTTP/2 yerine HTTP/3 kullanılıyor mu kontrol et
curl -v --http3 https://localhost:3443/
```

## Sorun Giderme

### OpenSSL Hataları

```
./Configure: error: no acceptable C compiler found in $PATH
```
**Çözüm:**
```bash
sudo apt-get install -y build-essential gcc
```

### Apache Derleme Hatası

```
configure: error: APR not found
```
**Çözüm:** APR ve APR-Util'in doğru yollarını belirt:
```bash
./configure --with-apr=/path/to/apr-1.7.4 --with-apr-util=/path/to/apr-util-1.6.3
```

### Port Zaten Kullanımda

```
bind: Address already in use
```
**Çözüm:**
```bash
# Mevcut process'i bulun
sudo lsof -i :8443
# Process'i durdurun
sudo kill -9 <PID>
```

### Sertifika Hatası

```
X509: Certificate verify failed
```
**Çözüm:** Self-signed sertifikayı kabul et:
```bash
curl -k https://localhost:8443/  # -k flag'i ekle
```

## Güvenlik Notları

⚠️ **Bu kurulum geliştirme/test amaçlıdır!**

Prodüksiyonda:
- Self-signed sertifikaları CA sertifikasıyla değiştir
- Güvenlik duvarını yapılandır
- HTTPS'yi HTTP'ye yönlendir
- Log dosyalarını düzenli kontrol et
- Sertifikaları periyodik olarak yenile

## Sonraki Adımlar

1. Paket istatistiklerini ölçmek için `tls-handshake-latency-analysis.txt` dosyasını bak
2. Performans testleri için `tests/` klasöründeki script'leri çalıştır
3. GitHub'a depo oluştur ve kodları yükle

---

**Son Güncelleme:** Kasım 2025
**Uyumlu Sistemler:** Ubuntu 24.04 LTS, Raspberry Pi OS, CentOS 8+
