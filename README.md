# WiFi Stability Engine

Android Wi-Fi stability optimizer, Kotlin. Version 0.2.0 adds an opt-in DNS-only local VPN with encrypted DNS-over-HTTPS forwarding, a measured resolver choice, and a bounded in-memory DNS cache.

The project source is stored in `wifi-stability-engine-source.zip`. Open **Actions → Build Android APK → Run workflow** to run unit tests, Android lint, and assemble the debug APK. A successful run publishes the APK as the `wifi-stability-engine-debug-apk` artifact for 30 days.

The optimizer routes only DNS packets for one synthetic DNS address into the local VPN; no default route is installed. Ordinary app traffic is not tunneled. The selected DNS provider can see the domain names looked up. DNS caching may reduce repeated lookup delays but cannot increase ISP link bandwidth or large-download throughput. The service stops when Wi-Fi is lost.

Limitations in 0.2.0: IPv4 UDP DNS only; no DNS-over-TCP, general IPv6 DNS capture, or interception of apps using their own DNS-over-HTTPS.