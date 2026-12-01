# Meridian Customer App for iOS – Native SwiftUI App

**Area:** Mobile (iOS)

Many Meridian customers will shop from an iPhone, and they expect an app that feels native: fast, accessible, and respectful of their privacy. They also expect to see exactly where their delivery is without refreshing the screen. Your task is to build the native iOS customer app for a Meridian pharmacy storefront.

## Core Requirements

1. **Core app.** Build the customer journey in SwiftUI: browse and search OTC products by category, product details, cart, checkout with a mock payment step, delivery-address entry, and an order-tracking screen with a status timeline (e.g., Placed → Preparing → Out for Delivery → Delivered). Use local JSON or a mock API.
2. **Architecture.** A clear architecture (e.g., MVVM) with a networking layer built on async/await and Codable, loading and error states on every screen, and a persisted cart and order history (SwiftData, Core Data, or similar).
3. **Permissions and privacy.** Order-status notifications with a sensible flow when permission is denied; "Use my current location" for the delivery address, handling approximate vs. precise location, with manual entry as a fallback; and a privacy manifest describing the app's data use.
4. **Accessibility.** Full VoiceOver support, Dynamic Type up to the largest accessibility sizes without broken layouts, and support for dark mode and increased contrast.
5. **Device and OS coverage.** Support the current and previous major iOS versions, and verify layouts on a small iPhone, a large iPhone, and an iPad.
6. **Testing.** Unit tests for view models and networking, and UI tests (XCUITest) for the checkout flow.

## Stretch Goals (Optional)

- A Live Activity and Dynamic Island view showing delivery progress.
- A home screen widget for active orders.
- Spanish localization.
- A TestFlight build.

## What to Submit

- A GitHub repository with a README covering setup, the architecture, key design decisions, and your AI Usage section.
- Screenshots across devices, in light and dark mode, and at the largest text size.
- A 5–7 minute demo video of the app running in the Simulator or on a device.
