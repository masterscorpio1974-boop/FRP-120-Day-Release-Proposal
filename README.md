Update — December 22, 2026: This proposal has been officially submitted to Google through the Android Issue Tracker, tracking number 599720357, and is now Assigned to a member of the Google team for review: https://issuetracker.google.com/issues/599720357

— MASTER S
Julio Cesar Llanas Rodriguez
@masterscorpio1974
Developer
Creator of RTTC/RTTS — Real-Time Telemetry Channel for the IAs | AI Safety Advocate & Independent Researcher
Self-Taught Researcher & Open Source Contributor | And Every Day Learner
San Luis Potosí City, Mexico
Hugging Face: https://huggingface.co/MasterS1974
GitHub: https://github.com/masterscorpio1974-boop/Real-Time-Telemetry-Standard

# Proposal for a Time-Limited Factory Reset Protection (FRP) Release Policy

![Julio Cesar Llanas Rodriguez, aka MASTER S](master-s.jpg)

**Submitted to:** Android Security & Platform Team, Google
**Subject:** A 120-Day Unreported Device Release Framework to Reduce Electronic Waste and Support Low-Income Users

## 1. Introduction

My name is Julio Cesar Llanas Rodriguez, aka MASTER S, from San Luis Potosí, Mexico. I am not an engineer at a large corporation. I am a self-taught independent researcher and developer, creator of RTTC/RTTS — Real-Time Telemetry Channel for the IAs — and an everyday learner.

This proposal is born from personal experience and from observing a recurring problem in developing countries, where second-hand markets are often the only accessible way for low-income families to obtain a mobile device. In much of Latin America, a second-hand phone is not a luxury. It is the only option.

## 2. Personal Background

Before I learned what I know today, I purchased a mobile phone in an aftermarket. I paid for the device in good faith. After purchasing it, I discovered that the device was locked by Factory Reset Protection (FRP).

Because the previous owner had not removed their Google account and I had no invoice, no access to that account, and no way to contact the seller, the device became unusable. I lost my money entirely.

That experience was not the result of theft on my part. It was the result of a system that does not distinguish between a stolen device and an abandoned, resold, or unpaid device that was never reported.

## 3. The Problem

Currently, FRP remains active indefinitely unless the original account is used to unlock the device.

This creates three negative consequences:

**a) Financial loss for low-income buyers:** In Mexico and many other developing countries, people frequently buy phones in street markets, tianguis, pawn shops, and second-hand stores. Many of these sellers do not provide an invoice, do not remove their Google account, or sell a device they have not finished paying for. The final buyer, who often has limited resources, absorbs the loss.

**b) Increase in electronic waste:** Perfectly functional devices become permanently unusable. According to the United Nations (UNITAR and the WEEE Forum), 5.3 billion mobile phones fall out of use and become waste in a single year worldwide, and the Global E-waste Monitor 2024 reports 62 million tonnes of e-waste generated annually, of which only 22.3% is formally recycled. There is no public figure for how many of those devices are discarded specifically because of an abandoned FRP lock, but in local markets and pawn shops in Mexico I observe devices with perfectly working hardware rendered unusable by software locks that no one ever claimed.

**c) Lack of shared responsibility:** At present, all responsibility falls on the final buyer. Neither the original owner who failed to remove their account, nor the financing company that failed to report a non-payment, is required to act within a defined period. If no one reports the device, the lock remains forever, with no expiration or review.

## 4. The Proposal: 120-Day Unreported Device Release

I propose the implementation of a 120-day unreported device release framework:

1. When a device is factory reset, FRP is triggered, and the device connects to the internet, a 120-day reporting window begins. The count starts at that first connection, not at the reset, so a device kept offline in a drawer does not run out the clock in silence.
2. At that moment, Android actively notifies the original owner — by email and push notification to the recovery account — that the device was reset, with two clear options: unlink it with one tap if it was sold or given away, or report it now if it was stolen or lost. The device itself shows on screen how many days remain and how to report it.
3. During these 120 days, the original owner, the carrier, or the financing company has the opportunity and responsibility to report the device as stolen, lost, or unpaid through an official channel.
4. If the report is submitted, the FRP lock remains active indefinitely, and the device remains protected.
5. If no report is submitted within the 120-day period, and the device IMEI is not flagged in the GSMA IMEI Database or in carrier blacklists, the FRP lock would be automatically released at the end of day 120.
6. After release, the device could be set up with a new Google account, passing Google's standard security checks, and return to normal use.

This model is based on a simple principle: protection requires responsibility. If the interested party does not act within a reasonable timeframe, even after being actively notified, the device should not remain locked forever.

## 5. Benefits of the Proposal

**a) Protection for theft victims is preserved:** Anyone who has truly had their device stolen is actively notified at the moment of reset and retains 120 days to report it. This is a sufficient period to file a police report and notify the carrier or manufacturer.

**b) Reduction of electronic waste:** Devices that are not reported would have a second life, instead of becoming waste, in line with sustainability and circular-economy goals.

**c) Access for low-income communities:** Families who cannot afford a new device would have access to functional second-hand devices at affordable prices.

**d) A safer ecosystem:** Today, abandoned locks feed an unofficial market of bypass tools that expose users to malware. A defined, official release path reduces that demand. Protection resources can focus on actively reported theft cases, checked against the GSMA IMEI Database and carrier blacklists, instead of on devices no one has claimed.

**e) Encourages accountability:** Original owners would be incentivized to remove their accounts before selling, and financing companies would be incentivized to report unpaid devices promptly, rather than leaving the problem to the final buyer.

## 6. Proposed Safeguards

To prevent misuse, I suggest the following safeguards:

- The 120-day period begins only after a verified factory reset and the device's first connection to the internet.
- The original owner is actively notified at the start of the window, with one-tap unlink or report options.
- The device IMEI must be checked against the GSMA IMEI Database and carrier blacklists before release.
- Only one release per device would be permitted, and the release would be logged.
- Financing companies and carriers would have access to a simple reporting portal to flag unpaid or stolen devices within the window.
- This proposal concerns the user-account lock (FRP) managed by Android. Financial locks (MDM / device lock controllers) remain the responsibility of carriers and financing companies, who keep control of theft and non-payment reporting through IMEI and MDM.

## 7. Conclusion

I do not propose the elimination of Factory Reset Protection. I recognize its value in deterring theft and protecting user data.

I propose a balanced reform: if a device is not reported as stolen, lost, or unpaid within 120 days of active notification, it should be given the opportunity to serve again.

Why safeguard a device that its very owner neither cared for nor protected?

No one paid for that device to remain locked forever. Not the buyer, not the manufacturer, and not Google. If no one takes responsibility for reporting it, we should not punish the final user or condemn a functional device to become waste.

I invite the Android Security & Platform Team to consider testing this framework as a limited pilot program in specific regions, such as Latin America, where the second-hand market is vital, to observe its real-world impact before any wider implementation.

This policy would protect victims, encourage responsibility, reduce electronic waste, and provide opportunity to people with limited resources who deserve a working device.

Thank you for considering this proposal.

Respectfully,
**Julio Cesar Llanas Rodriguez, aka MASTER S**
Creator of RTTC/RTTS — Real-Time Telemetry Channel for the IAs,  
AI Safety Advocate & Independent Researcher,  
Self-Taught Researcher & Open Source Contributor,  
And Every Day Learner,  
San Luis Potosí, Mexico
Google closed my FRP proposal as "Obsolete" because I raised it as an Android user, not a developer.

Issue 599720357: https://issuetracker.google.com/issues/599720357

Why does Google not listen to its users?

I resubmitted it as a developer: Issue 600036586
https://issuetracker.google.com/issues/600036586

Let's hope this time they actually take us into account.

— MASTER S
Julio Cesar Llanas Rodriguez
@masterscorpio1974
Developer
Creator of RTTC/RTTS — Real-Time Telemetry Channel for the IAs | AI Safety Advocate & Independent Researcher
Self-Taught Researcher & Open Source Contributor | And Every Day Learner
San Luis Potosí City, Mexico
Hugging Face: https://huggingface.co/MasterS1974
GitHub: https://github.com/masterscorpio1974-boop/Real-Time-Telemetry-Standard

