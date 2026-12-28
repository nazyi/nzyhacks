---
categories: [dokumantasyon]
layout: post
description: "Normal kullanıcıyla açılmayan bir uygulamanın Trend Micro Behavior Monitoring tarafından engellendiğini loglardan bulmak ve exception ekleyerek çözmek."
tool: Trend Micro
doc_type: troubleshooting
logo: "/assets/images/blog_icon/trendmicro.png"
author: nazy
title: Trend Micro Troubleshooting Part 2 - App Is Blocked by Trend Micro
tags: [Trend Micro, Troubleshooting]
order: 50
wide_content: true
translation_url: /en/TrendMicro-Troubleshooting-2
---

Selam, sorun giderme serisinin ikinci bölümüyle devam ediyoruz. Bu bölümde karşılaştığım bir sorunun çözümünü anlatacağım.

## Belirtiler

- Uygulama yönetici olarak çalıştırıldığında açılıyor ama normal kullanıcıyla açılmıyor.
- Uygulamanın kurulumu yarım kalıyor ya da tamamlanmıyor.
- Windows Event Viewer'da yanıltıcı hatalar görünebiliyor.

Bu tarz sorunlarla karşılaşınca akla ilk olarak dosya izinleri veya firewall engellemeleri gelebilir. Fakat bunları çözmenize rağmen sorun devam ediyorsa, sebep antivirüsünüz de olabilir.

Bizim senaryomuzda sebep, Trend Micro'nun Behavior Monitoring özelliğinin uygulamayı engellemesiydi.

## Sebep: Behavior Monitoring

Trend Micro'nun **Behavior Monitoring > Malware Behavior Blocking** özelliği yalnızca dosyanın kendisine değil, davranışına ve çalışırken yaptığı işlemlere de bakar. Örneğin:

- Uygulama e-postadan veya internetten indirilmiş bir klasörden çalıştırılıyorsa,
- Kendi güncellemesini indirip çalıştırıyorsa,
- Sistem ayarlarına dokunuyorsa,

Trend Micro bunu şüpheli bulup engelleyebilir ve kullanıcıya herhangi bir uyarı göstermeyebilir. Böyle bir engelleme olup olmadığını bulmak için admin konsoluna geçelim.

## Tespit

1. Vision One konsolunda **Endpoint Security > Endpoint Inventory** sekmesinden ilgili cihazı bulun.
2. **Search / Detection logs** sekmesinde cihazın adını aratıp son 24 saati filtreleyin.
3. Şunlara bakın:
   - **Rule / Type:** Malware Behavior Blocking
   - **Action:** Deny / Blocked
   - **Process path:** Engellenen uygulamanın `.exe` yolu
   - **Object:** Uygulamanın neyi yapmaya çalışırken engellendiği (ör. "Download from email")

Aynı yol için birden fazla engelleme görüyorsanız sorun büyük ihtimalle Trend Micro'dan kaynaklanıyordur.

## Çözüm: Exception Eklemek

İlgili cihazın bağlı olduğu policy'nin adını öğrendikten sonra:

1. **Policies > ilgili policy > Behavior Monitoring** yolunu izleyin.

   <div style="text-align: center;">
     <img loading="lazy" src="{{ '/assets/images/trendmicro_troubleshooting2/behavior-monitoring-menu.webp' | relative_url }}" width="558" height="180" alt="Policy menüsünde Advanced Threat Protection altındaki Behavior Monitoring seçeneği">
   </div>

2. Behavior Monitoring sayfasında yukarıdaki **Exceptions** sekmesine geçin ve ilgili uygulamanın tam dosya yolunu yazarak listeye ekleyin.

   <div style="text-align: center;">
     <img loading="lazy" src="{{ '/assets/images/trendmicro_troubleshooting2/behavior-monitoring-exceptions.webp' | relative_url }}" width="1432" height="556" alt="Behavior Monitoring Exceptions sekmesindeki Approved Programs listesi; program adları ve yolları bulanık">
   </div>

3. **Deploy** butonuna basın ve policy'nin bütün cihazlara ulaşmasını bekleyin.

**Dipnot:** Bütün klasörü eklemek yerine yalnızca uygulamanın `.exe` dosyasının yolunu yazmak daha güvenlidir.

{% include mc-quiz.html id="tm-exception-tr" question=site.data.mc_tm_exception.question options=site.data.mc_tm_exception.options correct_label="Doğru!" wrong_label="Yanlış, doğru cevap:" %}

## Doğrulama

- **Policy Management** sayfasında, ilgili policy'nin yanında kaç cihaza deploy edildiğini ve kaçının pending durumda olduğunu görebilirsiniz. Örneğin **Deployed** kısmındaki mavi sayının üstüne tıklayıp policy'nin ulaştığı cihazların listesini açabilir, ilgili cihaza ulaşıp ulaşmadığını kontrol edebilirsiniz.
- Uygulama artık normal kullanıcıyla da açılıyor olmalı.
- Trend Micro loglarında bu yol için yeni bir Deny kaydı oluşmamalı.

## Notlar

- Exception eklemeden önce uygulamanın dijital imzasını kontrol edin: dosyaya sağ tık > **Özellikler > Dijital İmzalar**. Kaynağından emin olmadığınız bir uygulamaya exception vermeyin.
- "Yönetici olarak çalışıyor, normal kullanıcıyla çalışmıyor" belirtisi her zaman izin sorunu değildir. Güvenlik yazılımının loglarına mutlaka bakın.

## Hızlı Teşhis

Kendi uygulamanızda da aynı sorunun yaşanıp yaşanmadığını birkaç soruyla kontrol edebilirsiniz:

{% include decision-tree.html data=site.data.tm_block_tree %}
