---
categories: [dokumantasyon]
layout: post
lang: en
description: "Testing how to block USB storage devices on Windows and macOS with JumpCloud policies: discovering connected USB devices, policy settings, and results."
tool: JumpCloud
doc_type: guide
logo: "/assets/images/blog_icon/jumpcloud.png"
author: nazy
title: JumpCloud Policy - Restricting USB Storage
tags: [JumpCloud, Device Management]
order: 100
wide_content: true
permalink: /en/Jumpcloud-USB-Policy
translation_url: /Jumpcloud-USB-Policy
---

Hi! In this post I'll walk through the tests I ran to block USB storage devices with JumpCloud policies.

## Why?

Monitoring or restricting access to storage devices plugged into computers, in line with company policy, improves security.

## Discovery: Which USB Devices Are Being Plugged In?

You can discover the USB devices plugged into your computers by turning on JumpCloud's **Asset Discovery** setting. The discovered accessories are listed in the **Accessories** tab of the **Asset Manager** menu, which shows:

- Which device the accessory was plugged into
- The date and time the accessory was discovered
- The accessory's serial number, if it has one

For more detail, search for the device by name and go to **Insights > System and Hardware**. The tables there show:

- **USB Devices:** Connected USB devices
- **Logical Drives:** USB storage devices connected on Windows
- **Mounts:** Mounted disks on macOS

## Blocking Test: Windows

In JumpCloud, I went to **Device Management > Policy Management > Windows** and created a **Removable Storage** policy. I set execute, read, and write access to **Deny** for removable disks.

<div style="text-align: center;">
  <img loading="lazy" src="{{ '/assets/images/jumpcloud_usb_policy/windows-removable-disks-deny.webp' | relative_url }}" width="329" height="92" alt="Deny execute, read and write access options selected for Removable Disks">
</div>

### Result

| Test | Result |
|---|---|
| USB flash drive | ❌ Blocked, didn't appear as a drive in Windows |
| USB mouse | ✅ Worked |
| USB keyboard | ✅ Worked |

## Blocking Test: macOS

This time I created a **USB External Storage Restriction** policy for macOS and assigned it to my own computer for testing. To judge the result properly, I plugged in both a USB mouse and a USB flash drive.

### Result

After I unplugged the USB flash drive and plugged it back in, a notification from JumpCloud said it was blocked:

<div style="text-align: center;">
  <img loading="lazy" src="{{ '/assets/images/jumpcloud_usb_policy/macos-usb-blocked.webp' | relative_url }}" width="674" height="192" alt="JumpCloud Endpoint Security notification saying external disk mounting is disabled by policy">
</div>

After the notification, I couldn't access the USB flash drive in Finder. The mouse kept working without any problems.

{% include mc-quiz.html id="jc-usb-en" question=site.data.mc_jc_usb_en.question options=site.data.mc_jc_usb_en.options correct_label="Correct!" wrong_label="Wrong, the correct answer is:" retry_label="Try again ↺" %}

## Notes

- These policies have no block list or allow list based on serial number. In other words, you can't set up "block all USB drives but allow this specific one".
- Other device classes, such as SSDs and phones, may need additional settings.

## Is the Policy Working?

After assigning the policy to your own test device, you can use a few questions to check whether you're getting the expected result:

{% include decision-tree.html data=site.data.jc_usb_tree_en title="Quick check" back_label="← Back" restart_label="Start over ↺" %}
