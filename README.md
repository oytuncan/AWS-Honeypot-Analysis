# 🛡️ AWS Üzerinde T-Pot Honeypot Kurulumu ve Siber Tehdit Analizi

## 🎯 Proje Özeti
Bu projede, siber saldırı yöntemlerini analiz etmek ve saldırgan davranışlarını güvenli bir ortamda izlemek amacıyla Amazon Web Services (AWS) üzerinde "T-Pot Honeypot" sistemi kurulmuştur. Gerçek bir sunucu simülasyonu yapılarak saldırganların tuzağa düşmesi sağlanmış ve loglar analiz edilmiştir.

## 🛠️ Kullanılan Teknolojiler
* **Cloud Provider:** AWS (EC2, Security Groups)
* **İşletim Sistemi:** Debian 11 (Bullseye)
* **Platform:** T-Pot (The All In One Honeypot Platform)
* **Araçlar:** Docker, Elastic Stack (Kibana), Cowrie (SSH Trap), Suricata.

## 📊 Kurulum ve Mimari
1.  **Sunucu:** AWS üzerinde T-Pot gereksinimlerini karşılayan (4GB RAM) bir sanal sunucu ayağa kaldırıldı.
2.  **Port Yönetimi:**
    * Admin Paneli: Sadece kendi IP adresime özel (Port 64297).
    * Honeypot Tuzakları: Tüm dünyaya açık (Port 0-64000).
3.  **Docker:** Sistem üzerindeki 20+ güvenlik aracı Docker konteynerleri ile izole edildi.

## 🕵️‍♂️ Analiz ve Bulgular

### 1. Saldırı Haritası (Attack Map)
Sistemi aktif ettikten sonra dünyanın farklı bölgelerinden gelen bot saldırıları Kibana üzerinde görüntülendi.
![kibMap](https://github.com/user-attachments/assets/85b298c9-3b2e-46ef-b28f-5e31176c0051)



### 2. En Çok Denenen Şifreler
Saldırganların SSH üzerinden sisteme girmek için kullandığı "Wordlist" tespit edildi.

![PaLis](https://github.com/user-attachments/assets/f56deb35-2b1b-4b37-aa1a-913b1d7b5239)
###3.En çok Denenen İsimler
![Name](https://github.com/user-attachments/assets/405d5193-9c01-492d-bb56-db43481d5cd5)


## 🚀 Sonuç
Bu proje sayesinde bulut tabanlı sistem yönetimi, port güvenliği ve log analizi konularında pratik deneyim kazanılmıştır.
