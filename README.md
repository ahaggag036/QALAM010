# WiFi Stability Engine

Android Wi-Fi optimization project (Kotlin), planned version 0.2.0. The implementation adds an opt-in DNS-only local VPN with encrypted DNS-over-HTTPS forwarding, measured resolver selection, and a bounded in-memory DNS cache.

**Repository status:** repository initialized. The Android source bundle and GitHub Actions build workflow have not yet been uploaded successfully, so no APK artifact exists yet. The source bundle is available in the current ChatGPT conversation as `wifi-stability-engine-source.zip`.

The intended optimizer routes only DNS packets for one synthetic DNS address into the local VPN; no default route is installed. Ordinary app traffic is not tunneled. The selected DNS provider can see the domain names looked up. DNS caching may reduce repeated lookup delays but cannot increase ISP link bandwidth or large-download throughput. The service is designed to stop when Wi-Fi is lost.

Known first-release limits: IPv4 UDP DNS only; no DNS-over-TCP, general IPv6 DNS capture, or interception of apps using their own DNS-over-HTTPS. Android VPN consent is required and only one VPN can be active at a time.