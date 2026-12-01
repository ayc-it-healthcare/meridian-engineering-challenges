# Meridian Customer App – Cross-Version Android App in Flutter

**Area:** Mobile (Android)

Customers ordering from pharmacies on Meridian use a wide range of Android devices, from older budget phones to the newest flagships, and the app has to look right and behave correctly on all of them. Android has changed significantly between releases, especially around permissions, notifications, theming, and navigation, and we want to see how you handle that. Your task is to build a Flutter customer app for a Meridian pharmacy storefront that works reliably from Android 10 through Android 16.

## Core Requirements

1. **Core app.** Build the customer journey: browse and search OTC products by category, product details, cart, checkout with a mock payment step, delivery address entry, and an order-tracking screen with a status timeline (e.g., Placed → Preparing → Out for Delivery → Delivered). Use mock/local JSON data or Firebase; the choice is yours.
2. **Version range.** Support Android 10 (API 29) through Android 16 (API 36), targeting API 36.
3. **Version-specific behavior.** Handle the following correctly on every supported version:
   - Order-status notifications: notification channels and the runtime notification permission (Android 13+), with sensible behavior when the user denies it
   - "Use my current location" for the delivery address: runtime location permission, approximate vs. precise location (Android 12+), and a manual-entry fallback when permission is denied or permanently denied
   - Theming: Material 3 with dynamic color on Android 12+, a branded fallback palette on Android 10–11, and light/dark mode
   - Navigation and layout: edge-to-edge screens with correct system insets (enforced on Android 15+) and support for the predictive back gesture (Android 14+)
   - Screen sizes: small phones, large phones, and at least one tablet or foldable size
4. **Testing and compatibility matrix.** Run the app on emulators for at least four Android versions (for example, Android 10, 12, 13, and 16). Document a compatibility matrix (feature × version, pass/fail, screenshots), note any issues you found and how you fixed them, and include widget tests for key screens.

## Stretch Goals (Optional)

- Arabic localization with a full right-to-left (RTL) layout.
- Integration tests (`integration_test`) running in a GitHub Actions emulator matrix across multiple API levels.
- Offline support, such as a persisted cart and a cached product catalog.
- An accessibility pass: TalkBack labels and layouts that hold up at 200% font scale.

## What to Submit

- A GitHub repository with a README covering setup, architecture, your state-management choice, and your AI Usage section.
- An installable APK (a debug build is fine).
- Your compatibility matrix with screenshots (in the README or as a separate PDF).
- A 5–7 minute demo video showing the app running, including at least two different Android versions side by side (e.g., Android 10 and Android 16).
