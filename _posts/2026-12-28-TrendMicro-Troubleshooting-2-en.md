---
categories: [dokumantasyon]
layout: post
lang: en
description: "How to tell from the logs that Trend Micro Behavior Monitoring is blocking an app that won't open for a standard user, and how to fix it by adding an exception."
tool: Trend Micro
doc_type: troubleshooting
logo: "/assets/images/blog_icon/trendmicro.png"
author: nazy
title: Trend Micro Troubleshooting Part 2 - App Is Blocked by Trend Micro
tags: [Trend Micro, Troubleshooting]
order: 50
wide_content: true
permalink: /en/TrendMicro-Troubleshooting-2
translation_url: /TrendMicro-Troubleshooting-2
---

Hi, we're continuing with the second part of the troubleshooting series. In this part I'll walk through how I solved an issue I ran into.

## Symptoms

- The app opens when run as administrator, but not as a standard user.
- The app's installation stops halfway or never completes.
- Windows Event Viewer may show misleading errors.

With issues like this, file permissions or firewall blocks may be the first things that come to mind. But if the problem continues even after you've ruled those out, your antivirus could also be the cause.

In our scenario, the cause was Trend Micro's Behavior Monitoring feature blocking the app.

## Cause: Behavior Monitoring

Trend Micro's **Behavior Monitoring > Malware Behavior Blocking** feature looks not only at the file itself, but also at how it behaves and what it does while running. For example, if the app:

- is run from a folder that was downloaded from an email or the internet,
- downloads and runs its own update,
- changes system settings,

Trend Micro may find this suspicious and block it, possibly without showing the user any warning. To find out whether that's what happened, let's go to the admin console.

## Detection

1. In the Vision One console, find the device under **Endpoint Security > Endpoint Inventory**.
2. In the **Search / Detection logs** tab, search for the device name and filter for the last 24 hours.
3. Look at the following:
   - **Rule / Type:** Malware Behavior Blocking
   - **Action:** Deny / Blocked
   - **Process path:** The `.exe` path of the blocked app
   - **Object:** What the app was trying to do when it was blocked (e.g. "Download from email")

If you see more than one block for the same path, Trend Micro is most likely the cause.

## Solution: Adding an Exception

Once you know the name of the policy the device belongs to:

1. Go to **Policies > the relevant policy > Behavior Monitoring**.

   <div style="text-align: center;">
     <img loading="lazy" src="{{ '/assets/images/trendmicro_troubleshooting2/behavior-monitoring-menu.webp' | relative_url }}" width="558" height="180" alt="Behavior Monitoring option under Advanced Threat Protection in the policy menu">
   </div>

2. On the Behavior Monitoring page, switch to the **Exceptions** tab at the top and add the app to the list by entering its full file path.

   <div style="text-align: center;">
     <img loading="lazy" src="{{ '/assets/images/trendmicro_troubleshooting2/behavior-monitoring-exceptions.webp' | relative_url }}" width="1432" height="556" alt="Approved Programs list in the Behavior Monitoring Exceptions tab, with program names and paths blurred">
   </div>

3. Click **Deploy** and wait for the policy to reach all devices.

**Note:** Entering only the path of the app's `.exe` file is safer than adding the whole folder.

{% include mc-quiz.html id="tm-exception-en" question=site.data.mc_tm_exception_en.question options=site.data.mc_tm_exception_en.options correct_label="Correct!" wrong_label="Wrong, the correct answer is:" retry_label="Try again ↺" %}

## Verification

- On the **Policy Management** page, you can see next to the policy how many devices it has been deployed to and how many are still pending. For example, you can click the blue number under **Deployed** to open the list of devices the policy has reached and check whether the device is among them.
- The app should now open for a standard user too.
- No new Deny entry should appear in the Trend Micro logs for this path.

## Notes

- Before adding an exception, check the app's digital signature: right-click the file > **Properties > Digital Signatures**. Don't add an exception for an app if you're not sure where it came from.
- "Works as administrator, doesn't work as a standard user" isn't always a permissions issue. Always check your security software's logs.

## Quick Diagnosis

You can check whether your app has the same issue with a few questions:

{% include decision-tree.html data=site.data.tm_block_tree_en title="Quick diagnosis" back_label="← Back" restart_label="Start over ↺" %}
