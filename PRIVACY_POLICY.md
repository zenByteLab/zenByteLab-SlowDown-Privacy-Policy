# Privacy Policy for SlowDown

**Last updated:** December 14, 2025

**SlowDown** ("we", "our", or "us") is committed to protecting your privacy. This Privacy Policy explains how our application uses your data and permissions.

## 1. Data Processing and Device Permissions
**We do not transmit your personal data, browsing history, or app usage usage details to any external servers.** All core processing happens locally on your device.

### a. Installed Applications
We query your locally installed applications to allow you to select which apps you wish to manage. This list is processed entirely on your device and is never uploaded.

### b. Usage Statistics (`PACKAGE_USAGE_STATS`)
We use the usage statistics permission to:
- Monitor the amount of time you spend on the specific applications you have targeted.
- Calculate your remaining "Focus Battery" credit.
**This data is processed locally and never leaves your device.**

### c. Network Management (`VpnService`)
We use the Android `VpnService` (utilizing a local loopback via `Tun2Socks`) to:
- Enforce "Volumetric Throttling" (slowing down connection speeds) when you deplete your focus credit.
- Block network traffic for target apps during "Strict Mode".
**We do not inspect, log, or store your browsing history or traffic content.** The VPN is strictly a local tool for traffic shaping.

### d. Notifications (`POST_NOTIFICATIONS`)
We use notifications to:
- Display the persistent status of the focus monitor (required by Android for foreground services).
- Alert you when your focus credit is low or depleted.

### e. Boot Completion (`RECEIVE_BOOT_COMPLETED`)
We use this permission to automatically restart the focus monitor service when you reboot your phone, ensuring your focus protections remain active without manual intervention.

## 2. Payments and Subscriptions
All payments and subscriptions are handled securely and directly by **Google Play**.
- We use the `com.android.vending.BILLING` permission to verify your subscription status.
- **We do not have access to your credit card information or billing address.**

## 3. Third-Party Services
We use **Google Firebase Analytics** to collect **anonymous** usage data (e.g., crash reports, button interactions) to help us improve application stability and performance.
- This data is aggregated and does not identify you personally.
- [Google Analytics for Firebase Terms of Service](https://firebase.google.com/terms/analytics)

## 4. Data Retention
Since we do not store your personal data on our servers, there is no cloud retention policy. You can delete all locally stored preferences and statistics by uninstalling the application or clearing the app storage in your Android System Settings.

## 5. Contact Us
If you have any questions about this Privacy Policy, please contact us at:
zenbytedeveloper@gmail.com
