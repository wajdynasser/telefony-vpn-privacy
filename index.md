---
layout: default
lang: en
title: Telefony VPN Privacy Policy
other: /ar/
other_lang: ar
other_label: العربية
---
# Telefony VPN Privacy Policy

Last updated: 8 December 2026

## Who we are
This policy covers the Telefony VPN app and service ("Telefony VPN", "we"). Contact: yacoobnnnn@gmail.com.

## The short version
- We do not keep any record of what you do online: no browsing history, no DNS queries and no connection logs.
- We do not log your IP address. To prevent abuse, a hashed form of your IP address is kept temporarily and deleted automatically within 10 minutes. It is used for nothing else.
- You do not give us your name, email address or phone number.
- We do not sell, share or use your data for advertising, and the app contains no analytics, advertising or tracking code.

## What we store, and why
1. **An anonymous account number.** Telefony VPN creates a 16-digit number instead of asking for an email address or password. We store only a keyed one-way hash of it, so we cannot tell you the number if you lose it.
2. **Your devices' public keys.** Each device creates a WireGuard key pair. The private key never leaves the device. We store the public key, the tunnel address assigned to the device, and the server the device uses, so that the server accepts the connection. Logging out removes the device.
3. **Your subscription.** If you subscribe, Apple or Google processes the payment; we never see payment details.
   - We store your subscription status and end date, and a store reference to the purchase: Apple's transaction ID, or a one-way hash of Google's purchase token.
   - To connect a purchase to your account without personal data, the app passes the store a random identifier created for your account. It is not your account number.
4. **Session tokens.** These keep you signed in. We store only one-way hashes of them; they expire after 15 minutes (access) and 30 days (refresh).

## IP addresses
- Our account and subscription service (the API) never writes your IP address to its database or logs.
- To prevent abuse, a hashed form of your IP address is kept temporarily and deleted automatically within 10 minutes. In detail: to limit abuse, such as mass sign-ups or guessing account numbers, the API counts requests per network address. It counts under a keyed one-way hash of the address, kept only in memory, never on disk, and never with your account. Each count is deleted automatically when its time window ends, after 10 minutes at most. The hashing key is random, exists only in memory and is replaced every 10 minutes; after that, no one, including us, can link an old hash to an address.
- While you are connected, the VPN server you use holds your current IP address in memory, because it needs it to send your traffic back to you. It is not written to disk or to any log.

## What the app does with your traffic
While the VPN is on, the internet traffic of your apps goes through an encrypted tunnel to our server and from there to its destination. Websites therefore see the server's address instead of yours.

There are two exceptions on Android:
- **System components:** Android lets a few privileged system components (for example Google Play services) use the network directly. No VPN app can prevent this.
- **The app itself:** Telefony VPN's own encrypted connection to our API runs outside the tunnel.

The in-app help explains both.

## Data on your device
The app keeps your account number, session and settings on your device, encrypted by the phone's secure storage, so you can see your account number later. Logging out deletes the session and the device's key.

## Sharing
We do not sell, use or disclose to third parties any data about you or your traffic, for any purpose, other than operating the service described here. Apple and Google process subscription payments under their own privacy policies.

## Retention and deletion
Account data is kept while the account exists. Logging out on a device removes that device.

You can delete your account at any time in the app: **Account → Delete account**. This immediately erases the account, its devices, sessions, subscription status and store references from our database. Encrypted database backups that still contain it are deleted automatically within 14 days (and the hosting provider's server backups within 7 days after that). Deleting the account does not cancel a store subscription; cancel it in Google Play or the App Store.

If you can no longer open the app, email us your account number at yacoobnnnn@gmail.com. We cannot identify you any other way.

## Children
Telefony VPN is not directed at children under 13 (or the minimum age in your country).

## Changes
We will announce material changes in the app before they take effect.

## Contact
Telefony VPN, email: yacoobnnnn@gmail.com
