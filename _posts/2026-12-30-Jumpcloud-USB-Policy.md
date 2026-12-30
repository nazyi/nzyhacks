---
categories: [dokumantasyon]
layout: post
description: "JumpCloud Policy ile Windows ve macOS'ta USB depolama aygıtlarını engelleme testi: takılan USB'leri keşfetme, policy ayarları ve sonuçlar."
tool: JumpCloud
doc_type: guide
logo: "/assets/images/blog_icon/jumpcloud.png"
author: nazy
title: JumpCloud Policy - USB Depolama Kısıtlama
tags: [JumpCloud, Device Management]
order: 100
wide_content: true
translation_url: /en/Jumpcloud-USB-Policy
---

Selam! Bu yazıda, bilgisayara takılan USB depolama aygıtlarını JumpCloud Policy ile engellemek için yaptığım testleri anlatacağım.

## Neden?

Bilgisayarlara takılan depolama aygıtlarına erişimi ve bunların kullanımını şirket politikaları gereğince denetlemek veya kısıtlamak güvenliği artırır.

## Keşif: Hangi USB'ler Takılıyor?

JumpCloud'un **Asset Discovery** ayarını açarak cihazlara takılan USB aygıtlarını keşfedebilirsiniz. Keşfedilen aksesuarları **Asset Manager** menüsündeki **Accessories** sekmesinde görüntüleyebilirsiniz. Bu sekmede şu bilgiler yer alır:

- Aksesuarın hangi cihaza takıldığı
- Aksesuarın keşfedildiği tarih ve saat
- Varsa aksesuarın seri numarası

Daha ayrıntılı bilgi için cihazın adını arattıktan sonra **Insights > System and Hardware** bölümüne gidin. Buradaki tablolar şunları gösterir:

- **USB Devices:** Takılı USB aygıtları
- **Logical Drives:** Windows'ta takılı olan USB depolama aygıtları
- **Mounts:** macOS'ta bağlanmış diskler

## Engelleme Testi: Windows

JumpCloud'da **Device Management > Policy Management > Windows** yolunu izleyerek **Removable Storage** policy'sini oluşturdum. Çıkarılabilir diskler için çalıştırma, okuma ve yazma erişimini **Deny** olarak ayarladım.

<div style="text-align: center;">
  <img loading="lazy" src="{{ '/assets/images/jumpcloud_usb_policy/windows-removable-disks-deny.webp' | relative_url }}" width="329" height="92" alt="Removable Disks için Deny execute, read ve write access seçenekleri işaretli">
</div>

### Sonuç

| Test | Sonuç |
|---|---|
| USB bellek | ❌ Engellendi, Windows'ta sürücü olarak görünmedi |
| USB mouse | ✅ Çalıştı |
| USB klavye | ✅ Çalıştı |

## Engelleme Testi: macOS

Bu sefer macOS için **USB External Storage Restriction** policy'sini oluşturdum ve test etmek için kendi bilgisayarıma atadım. Sonucu doğru değerlendirebilmek için bilgisayara hem USB mouse hem de USB bellek taktım.

### Sonuç

USB belleği çıkarıp tekrar taktıktan sonra JumpCloud'dan engelleme bildirimi geldi:

<div style="text-align: center;">
  <img loading="lazy" src="{{ '/assets/images/jumpcloud_usb_policy/macos-usb-blocked.webp' | relative_url }}" width="674" height="192" alt="JumpCloud Endpoint Security bildirimi: harici disk bağlama policy ile devre dışı bırakıldı">
</div>

Bildirimden sonra USB belleğe Finder üzerinden erişemedim. Mouse ise sorunsuz çalışmaya devam etti.

{% include mc-quiz.html id="jc-usb-tr" question=site.data.mc_jc_usb.question options=site.data.mc_jc_usb.options correct_label="Doğru!" wrong_label="Yanlış, doğru cevap:" %}

## Notlar

- Bu policy'lerde seri numarasına göre engelleme veya izin verme listesi yok. Yani "tüm USB'leri engelle ama belirli bir USB'ye izin ver" şeklinde bir ayar yapılamıyor.
- SSD ve telefon gibi farklı aygıt sınıfları ek ayarlar gerektirebilir.

## Policy Çalışıyor mu?

Policy'yi kendi test cihazınıza atadıktan sonra beklediğiniz sonucu alıp almadığınızı birkaç soruyla kontrol edebilirsiniz:

{% include decision-tree.html data=site.data.jc_usb_tree %}
