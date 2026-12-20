# Review Firefly

*Built at PHAGE · Prototype · [Open source](https://github.com/phageco/review-firefly)*

**Problem.** Indie app developers check their store consoles over and over for new reviews. A calm signal in the room would tell them a review came in, without another screen.

**Who it's for.** App developers and product teams. The first unit is in use with a solo Android developer.

**What it does.** A mason jar with an ESP32-S3 board inside glows green for 4–5 star reviews and red for 1–3 stars, in slow firefly-style pulses. Wi-Fi setup happens on a phone through a captive portal, so the builder never needs the owner's password, and a demo mode lets the builder test it end to end before a store account is connected. The relay and the device are separate, so the jar can show any feed that boils down to a time and a score, such as pipeline changes, monitoring thresholds or market signals.

**How it's built.** The device runs Arduino on an ESP32-S3, with WiFiManager for setup, settings stored in flash, and a poll every 2 minutes. A Google Apps Script web app logs in to the Google Play Developer API with a service-account JWT, caches the results, and hands the jar a minimal feed of timestamps and star counts, so the credentials never touch the device. It's a no-solder proof of concept with about $20 in parts. It was my first hardware build, made with Claude as a coding partner.

**Status.** Prototype from October 2026. The code is MIT licensed.
