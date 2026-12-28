---
categories: [modul]
layout: post
description: "Cisco Ethical Hacker kursunun üçüncü bölümünün aktif bilgi toplama kısmının ilk parçasıdır. Nmap tarama türleri ve numaralandırma (enumeration) yöntemleri, örnek araç ve komutlarla açıklanmıştır."
logo: "/assets/images/cisco.png"
author: nazy
title: Cisco Ethical Hacker Modül 3 - Active Recon (1/2)
tags: [Cisco, Aktif Keşif]
order: 4
translation_url: /en/Cisco_Module3_Active
---

## Module 3: Information Gathering and Vulnerability Scanning

### 3.2 Performing Active Reconnaissance

Pasif bilgi toplamaktan sonra sıra aktif bilgi toplamaya geldi. İlk aşamada hedefler hakkında pasif bilgiler elde ettik örnek olarak host isimleri, çeşitli email veya subdomain isimleri vb. Sırada bu tespit edilen sistemlerin internet üzerinde herkese açık mı yoksa bir güvenlik duvarı arkasında mı diye kontrol etmek geliyor. Port taraması yaparak sistem hakkında daha fazla bilgi toplamaya çalışıyoruz.

Port taramasında kullanılan en yaygın nmap aracının çıktılarını ufak bir açıklama yapmak istedim.

| Durum | Nmap'taki Gösterim | Örnek |
|---|---|---|
| open | `80/tcp open http` | Web sunucusu aktif |
| closed | `22/tcp closed ssh` | SSH servisi çalışmıyor |
| filtered | `443/tcp filtered https` | Firewall var, yanıt engelleniyor olabilir |

#### 3.2.1 Nmap Scan Types

Nmap üzerinde amaca göre birçok scan türü vardır. Bazıları aşağıda yer almaktadır.

**TCP Connect Scan ( -sT)**

Nmap default olarak farklı belirtilmedikçe hedef sistemle TCP bağlantısı kurmaya çalışır. Her porta TCP paketi atılarak gelen cevaba göre portun durumu belirlenir. Yani bu scan türü kapı açık mı diye bakmak için cidden kapıdan içeri girer veya kapıyı çalar. Böyle olduğu için de hedef sistemler üzerinde log tutuluyorsa loglar üstünde attacker IP bilgisi yer alabilir.

| Durum | Açıklama |
|---|---|
| Open (Açık) | Hedef port açık ve bir uygulama dinliyor. Genellikle TCP 3-way handshake başarılı olur. |
| Closed (Kapalı) | Port aktif ama üzerinde dinleyen bir servis yok. Hedef RST (Reset) paketiyle yanıt verir. |
| Filtered (Filtrelenmiş) | Paket hedefe ulaşamıyor veya engelleniyor. Güvenlik duvarı tarafından filtrelenmiş olabilir. |

**UDP Scan (-sU)**

Genellikle TCP portları aranır fakat örneğin DNS, SNMP ve DHCP gibi sunucular UDP kullandıkları için amaca göre UDP portlarını da taramanız gerekebilmektedir.

| Durum | Açıklama |
|---|---|
| Open (Açık) | Port açık ve uygulama katmanından geçerli bir yanıt döndü (örneğin DNS cevabı). |
| Closed (Kapalı) | Hedef ICMP "Port Unreachable" mesajı gönderdi (Tip 3, Kod 3). |
| Filtered (Filtrelenmiş) | Hiç yanıt alınamadı, ya paket filtrelendi ya da ICMP yanıtı engellendi. |

**TCP FIN Scan (-sF)**

Bazen SYN taraması ağ filtresi veya firewall tarafından seçildiği için engellenebilir. Eğer böyle bir şey olursa farklı bir tarama yapmanız gerekebilir. TCP FIN taraması ile bunu gerçekleştirebilirsiniz. Hedef porta FIN paketi gönderilir, eğer port cidden kapalıysa RST paketi gönderir eğer port herhangi bir paket göndermezse portu açık varsayabilirsiniz. Çünkü FIN paketini görünce portun doğal hareketi onu görmezden gelmek olurdu.

\*Windows makinelerini bu tarama ile taramak doğru sonuçlar vermeyebilir. Çünkü Windows makineler portların durumuna bakmaksızın pakete cevap vermektedir.

| Durum | Açıklama |
|---|---|
| Open (Açık) | Port açıksa, hedef hiçbir yanıt göndermez (bağlantı kurmaya çalışılmaz, çünkü FIN paketi alındığında port yanıt vermez). |
| Closed (Kapalı) | Port kapalıysa, hedef RST (Reset) paketi gönderir. |
| Filtered (Filtrelenmiş) | Hiç yanıt alınamaz veya yanıt bir güvenlik duvarı tarafından engellenmiş olabilir. |

**Host Discovery Scan (-sn)**

Bir ağ üzerindeki hostları keşfetmek için kullanılır. Ağa özel farklı ICMP mesajları atarak aktif olan hostları belirler.

**Zamanlama Opsiyonları**

6 çeşit zamanlama seçeneği -T parametresi ile ayarlanabilir. Aşağıda seçenekler vardır.

\-T0: Diğer adıyla paranoid, fark edilmemek için çok yavaş paket gönderir.

\-T1: Sneaky, yavaş paket gönderir.

\-T2: Polite, daha az bant genişliği için yavaşlar.

\-T3: Default, hedefin cevabına göre dinamik olarak paket gönderir.

\-T4: Aggressive, hızlı paket gönderir.

\-T5: Insane, çok hızlı paket gönderir, açık portları da atlayabilir.

#### 3.2.2 Types Of Enumeration

Bilgi toplama aşamasında gerçekleştirilmesi gereken numaralandırma tekniklerine sıra geldi. Numaralandırma dediğimiz terim hedef sistem üzerindeki aktif kaynakları ve servisleri daha ayrıntılı şekilde keşfetmektir.

Yani sadece kapı açık mı? diye değil kapının arkasında ne var, kim var? diye kontrol etmektir.

Birkaç numaralandırma başlığına bakalım.

##### Host Enumeration

Host numaralandırması bilgi toplama aşamasında yapılması gereken ilk görevlerden biridir. İki tarzda gerçekleşebilir:

- **Dış ağda**: Sadece test kapsamındaki IP adreslerini taramaya özen gösterin.
- **İç ağda:** Hedefin kullandığı tüm IP alt ağları taranır.

##### User Enumeration

Kullanıcı bilgilerini toplamak için birden fazla araç ve yöntem vardır. Bunlardan en basit örneği olarak 445 portunu kullanan SMB (Server Message Block), protokolünü verebiliriz.

Aşağıda SMB mesaj illüstrasyonunu inceleyelim.

<pre class="ascii-diagram">
[Attacker]                              [Target SMB Server]
    |                                            |
    | -----> TCP bağlantısı (port 445) -------->|
    |                                            |
    | -----> Negotiate Protocol Request ------->|
    | <----- Negotiate Protocol Response -------|
    |                                            |
    | -----> Session Setup Request ------------>|
    |        (anonim veya boş kullanıcı ile)     |
    | <----- Session Setup Response ------------|
    |                                            |
    | -----> Tree Connect Request (IPC$) ------>|
    | <----- Tree Connect Response --------------|
    |                                            |
    | -----> NetShareEnum / NetUserEnum -------- |
    |        (kullanıcı, paylaşım veya grup sorgusu)
    | <----- Listeleme Cevabı (varsa) -----------|
    |                                            |
    | -----> TCP bağlantısını kapat ------------|
    |                                            |
</pre>

SMB\_COM\_NEGOTIATE: Sunucuya hangi protokolleri veya bayrakları desteklediğini sorduğu mesajdır. Sunucu da desteklediği protokoller ve bayrakları söyleyerek geri mesaj atar.

SMB\_COM\_SESSION\_SETUP\_ANDX: Bu mesajda saldırgan, oturum açmak için izin ister. Ben guest kullanıcısıyım. Şifrem bu bağlanabilir miyim?

##### Group Enumeration

Bu işlem hedef ortamdaki kullanıcılarının hangi yetki rollerinin kullanıldığını anlamak için yapılır. Böylece yol haritası biraz daha belirginleşir. Yetki yükseltme denemeleri için yol gösterici olur.

Örnek nmap syntax’i;

<div class="code-window">
<br>
<span class="highlight">kali@kali</span> nmap --script smb-enum-groups.nse -p 445 host
</div>

nmap taramasının sonucunda gelen çıktıda yer alan RID ve SID terimlerini inceleyelim.

- **SID:** Bir gruba ya da kullanıcıya ait benzersiz kimlik numarasıdır.
- **RID:** SID’nin sonundaki kısımdır ve kullanıcı veya grubu Windows bazında tanımlar.

| RID | Açıklama |
|---|---|
| 500 | Administrator |
| 501 | Guest |
| 512 | Domain Admins (Grup) |
| 513 | Domain Users (Grup) |
| 1000+ | Genellikle normal kullanıcı |

##### Network Share Enumeration

Bir ağda dosya, klasör ve yazıcı paylaşan sistemleri tespit etmeye Network Share Enumeration denir. Bunları bulmaya yönelik örnek nmap komutu aşağıda yer almaktadır.
<div class="code-window">
<br>
<span class="highlight">kali@kali</span> nmap --script smb-enum-shares.nse -p 445 host
</div>

##### Additional SMB Enumeration Examples

Bir sistemde çalışan uygulamaları ve işletim sistemlerini daha detaylı tanımlamak ve ek bilgi öğrenmek için;
<div class="code-window">
<br>
<span class="highlight">kali@kali</span> nmap -sC  target_ip
</div> 
  
Eğer hem daha detaylı bilgi hem de işletim sistemi tespiti de istersen;
<div class="code-window">
<br>
<span class="highlight">kali@kali</span> nmap -sC -sV -O  target_ip
</div> 

Ve tablo ile nmap smb enum scriptleri hakkında bilgi vermek istedim.

| Script Adı | Açıklama |
|---|---|
| `smb-enum-shares.nse` | Hedef sistemdeki paylaşıma açık dosya ve klasörleri listeler. |
| `smb-enum-users.nse` | Sistemdeki kullanıcı hesaplarını listeler (varsa). |
| `smb-enum-groups.nse` | Hedef sistemdeki kullanıcı gruplarını listeler. |
| `smb-enum-processes.nse` | SMB üzerinden çalışan işlemleri listeler (yetki gerektirir). |
| `smb-enum-sessions.nse` | Aktif SMB oturumlarını listeler (bağlı kullanıcılar vs.). |
| `smb-enum-domains.nse` | Etki alanı (domain) isimlerini listeler. |
| `smb-enum-services.nse` | Servis bilgilerini toplar (başlatılmış servisler gibi). |
| `smb-enum-lsa.nse` | Local Security Authority (LSA) bilgilerini listeler (detaylı güvenlik bilgisi). |
| `smb-enum-servers.nse` | SMB sunucu bilgisini ve özelliklerini tanımlar. |

SMB üzerinden bilgi çekmek için bir farklı tool olan enum4linux da vardır.
<div class="code-window">
<br>
<span class="highlight">kali@kali</span> enum4linux target_ip
</div> 
 
Başka bir örnek smbclient toolu.
<div class="code-window">
<br>
<span class="highlight">kali@kali</span> smbclient -L target_ip<br><span class="highlight">kali@kali</span> smbclient  //target_ip/user
</div> 

##### Web Page Enumeration/Web Application Enumeration

Hedef host üzerinde bir web server çalıştığını belirlersek, saldırı ara yüzünü belirlemek için nmap scripti olan http-enum scriptini kullanabiliriz. Bu script sayesinde klasör veya dosya pathlerini brute-force kullanarak bulabiliriz.
<div class="code-window">
<br>
<span class="highlight">kali@kali</span> nmap -sV --script=http-enum -p 80 target_ip
</div>  

Bahsedilmesi gereken bir farklı tool ise Nikto aracıdır. Nikto, açık kaynak kodlu web zafiyetlerini tarayan bir araçtır. Basit bir nikto kullanım komutuna aşağıda yer almaktadır.
<div class="code-window">
<br>
<span class="highlight">kali@kali</span> nikto -h target_ip
</div>

##### Service Enumeration

Uzaktaki bir sistemde çalışan servislerin (hizmetlerin) belirlenmesi işlemidir. Aşağıdaki komut ile uzaktaki bir Windows sisteminde hangi servislerin çalıştığını detaylı olarak tespit etmek mümkündür.
<div class="code-window">
<br>
<span class="highlight">kali@kali</span> nmap --script smb-enum-processes.nse -p 445 --script-args smbuser=user,smbpass=pass target_ip
</div> 

##### Exploring Enumeration via Packet Crafting

Paket oluşturarak bilgi toplama yaparken, Scapy en çok tercih edilen toollar arasındadır. Scapy, paket oluşturma için kullanılan Python tabanlı bir sistemdir. Scapy kullanmak için root izni gerekmektedir ve terminale direkt sudo scapy yazıldığında kullanabilmektedir.

Örnek, malicious\_payload ile ICMP paketi oluşturmak için aşağıdaki komutu kullanabiliriz.
<div class="code-window">
<br>
<span class="highlight">kali@kali</span> send(IP(dst="192.168.88.251")/ICMP()/"malicious_payload")
</div>

Bu paketi gönderirken aynı sırada tshark ile kendi ağımızı dinlersek ICMP paket isteğini görüntüleyebiliriz. 

<div style="text-align: center;">
  <img loading="lazy" src="{{ '/assets/images/ciscomodule3_active/tshark.webp' | relative_url }}" width="700" height="200" alt="tshark ile dinlenirken yakalanan Scapy ICMP paket isteği">
</div>

\*tshark, Wireshark’ın terminal sürümüdür.

Scapy üzerinde kullanılabilecek birçok protokol vardır. Bu protokolleri listelemek için **ls()** fonksiyonunu kullanabilirsiniz. Mesela TCP protokolünü destekleyen formatları görmek için **ls(TCP)** komutunu kullanabilirsiniz.

explore() komutu ile Scapy ara yüzüne erişip format ve protokolleri inceleyebilirsiniz.

#### 3.2.3 Lab – Enumeration with Nmap

##### Part 1 Investigate Nmap

**Step 1: Investigate Nmap Options and Features**

Common NMAP ayarlarına bakalım. man nmap diyerek aşağıdaki parametreleri bulabilirsiniz.

- **-A:** Aggressive scan (OS keşfi, versiyon keşfi, script taraması ve traceroute'u kapsar)
- **-O:** OS detection
- **-p:** Port scope
- **-sF:** TCP FIN scan
- **-sS:** TCP SYN scan
- **-sT:** TCP scan
- **-sV:** Açık portların servis ve versiyon bilgisini bulma
- **-T<0-5>:** Tarama hızını ayarlama
- **-v:** Çıktının ayrıntısını artırır
- **--open:** Sadece açık portları gösterir

##### Part 2 Perform Basic Nmap Scans

Senaryomuza göre DMZ alanında bir hostta şüpheli davranış varmış. İlk olarak DMZ scope aralığında aktif kaç host olduğuna bakalım.

**Step 1: Initiate a basic Nmap scan of the target computer**
<div class="code-window">
<br>
<span class="highlight">kali@kali</span> nmap -sn 10.6.6.0/24
</div> 

Verilen çıktıda toplamda 7 tane hostun aktif olduğunu görüyoruz.

Wireshark üzerinde 10.6.6.23 hostunun şüpheli olduğu söyleniyor spesifik olarak onu inceleyelim.

<div style="text-align: center;">
  <img loading="lazy" src="{{ '/assets/images/ciscomodule3_active/sudonmap.webp' | relative_url }}" width="500" height="360" alt="nmap -sn taramasında tespit edilen 7 aktif host listesi">
</div>

**Step 2: Obtain additional information about the host and services**

Hostun 21 numaralı portu olan FTP servisi hakkında daha fazla bilgi alalım.

<div style="text-align: center;">
  <img loading="lazy" src="{{ '/assets/images/ciscomodule3_active/21ftp.webp' | relative_url }}" width="400" height="100" alt="21 numaralı FTP portu hakkında elde edilen ek bilgiler">
</div>

\-A parametresi, OS keşfi, versiyon keşfi ve script taraması gibi çoğu maddeyi kapsar. Fakat kullanırken IDS tarafından tespit edilebilirsiniz. Daha fazla bilgi edinmek için aşağıdaki komutu girelim.
<div class="code-window">
<br>
<span class="highlight">kali@kali</span> nmap -p21 -sV -A 10.6.6.23
</div> 

<div style="text-align: center;">
  <img loading="lazy" src="{{ '/assets/images/ciscomodule3_active/ftpvstpf.webp' | relative_url }}" width="650" height="360" alt="nmap -A taramasında görülen anonim FTP girişi ve txt dosyaları">
</div>

Çıktıda gözüktüğü gibi anon girişi kabul edilmektedir ve birkaç tane txt dosyası yer almaktadır.

**Step 3: Investigate SMB services with scripts**

Server Message Block yani SMB hem Windows hem de Linux makinelerde dosya paylaşımı desteklemektedir. 139 ve 445 numaralı portlarda çalışmaktadır. Bu portlar hakkında nmap ile daha fazla şey öğrenelim.

<div style="text-align: center;">
  <img loading="lazy" src="{{ '/assets/images/ciscomodule3_active/worksgruup.webp' | relative_url }}" width="600" height="400" alt="139 ve 445 portlarında nmap ile elde edilen SMB workgroup bilgisi">
</div>

Daha önce de bahsettiğimiz gibi nmap içinde bazı scriptler sayesinde istenilen sistem hakkında daha detaylı bilgi sahibi olunabilir. Hazır SMB portlarının açık oluğunu gördüğümüze göre nmap üzerindeki SMB scriptlerini çalıştırıp daha fazla bilgi edinebiliriz.

<div class="code-window">
<br>
<span class="highlight">kali@kali</span> nmap --script smb-enum-users.nse -p139,445 10.6.6.23
</div> 

<div style="text-align: center;">
  <img loading="lazy" src="{{ '/assets/images/ciscomodule3_active/netbios.webp' | relative_url }}" width="600" height="230" alt="smb-enum-users.nse çıktısında bulunan Arbiter ve Masterchief kullanıcıları">
</div>

Çıktıda görüldüğü üzere iki tane kullanıcı adı bulabildik Arbiter ve Masterchief.

Şimdi de yine bir script kullanarak SMB üzerinde paylaşılmış dosyaları görelim.

<div style="text-align: center;">
  <img loading="lazy" src="{{ '/assets/images/ciscomodule3_active/hostscripy.webp' | relative_url }}" width="400" height="440" alt="SMB paylaşım taramasında bulunan gizli paylaşımlar ve anonim erişim izni">
</div>

Burada başında $ işareti olan 2 tane gizli paylaşım bulduk ve altta yer alan Anonymous Access: read/write olması çok kritik bir risktir.
