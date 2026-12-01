# Ticket Booking — Mobile

## Template copy

This repo is one of the name-substituted .NET MAUI 11 template copies in
`bookchaowalit-mobile`: it shares the layout (`src/<Name>.Core` class library +
xUnit tests in `tests/` + MAUI app at the root), the build setup and the CI of
the canonical template, [`bookchaowalit-mobile/productivity-time-tracker-mobile`](https://github.com/bookchaowalit-mobile/productivity-time-tracker-mobile).
Only the domain code and screens differ. Consolidation or archiving is pending
owner decision D5 (BD-033), see
`repository-catalog/portfolio/MOBILE-CONSOLIDATION-2026-10.md` in solo-empire.

CI builds and tests the core library, compiles shared XAML/C# without a workload,
builds the Android Debug package, and builds and launches the app on an iOS 27.2
simulator. The shared security workflow also runs in CI.

.NET MAUI app for **Ticket Booking** — pick seats for a show and book them.

Part of [Chaowalit Greepoke](https://bookchaowalit.com)'s 101 Portfolio Projects.

## Status

- `src/TicketBooking.Core` — plain `net11.0` class library with the app's domain
  logic, covered by xUnit tests in `tests/TicketBooking.Core.Tests` (26 tests).
- `TicketBooking.csproj` + XAML at the repo root — the .NET MAUI 11 app in the standard
  `dotnet new maui` layout (`App.xaml`, `AppShell.xaml`, `MauiProgram.cs`,
  `Platforms/Android`, `Platforms/iOS`, `Resources/`). One page, **Seats**: tappable 8×10 seat map coloured by tier/state, live quote with promo code, hold (10 min) and confirm via `BookingService`.
  State is in memory for now (see [docs/UPGRADE-PLAN.md](docs/UPGRADE-PLAN.md)).
- Verified locally without the MAUI workload: the shared XAML/C# compiles
  against `Microsoft.Maui.Controls` 11 with XamlC (`-p:MauiSharedCheck=true`,
  which builds a plain `net11.0` target and skips `Platforms/`). The Android and iOS heads have separate CI jobs.

## Core features (`TicketBooking.Core`)

- Seat ids (`C7`) with strict parsing; rectangular seat map with per-row tiers (Standard / Premium / VIP)
- "No orphan seat" rule: rejects selections that strand a single empty seat
- Time-limited seat holds, confirmation, and automatic release of expired holds
- Max 8 seats per booking, duplicate/unavailable/off-map seat checks
- Quotes: tier pricing, per-ticket fees, promo codes (discount never applies to fees), `decimal` money
- Short, unambiguous booking references (no 0/O/1/I)

## Tech Stack

- **Core:** C# / .NET 11 class library (nullable enabled, warnings as errors)
- **Tests:** xUnit
- **App:** .NET MAUI 11 — Android, iOS

## Getting Started

```bash
dotnet test tests/TicketBooking.Core.Tests                                    # core + unit tests
dotnet build TicketBooking.csproj -c Release -p:MauiSharedCheck=true          # app XAML/C# check, no workload needed
dotnet workload install maui-android && dotnet build TicketBooking.csproj -f net11.0-android   # Android app (needs Android SDK + JDK 21)
dotnet workload install maui-ios && dotnet build TicketBooking.csproj -f net11.0-ios -p:TargetFrameworks=net11.0-ios -p:RuntimeIdentifier=iossimulator-arm64
```

On Linux, the app uses the Android target. The iOS simulator build requires
macOS with Xcode 27.2 selected and the iOS 27.2 simulator runtime.

`global.json` pins SDK `11.0.100` and workload set `11.0.100.1`. Android builds
require JDK 21 and the Android 37 SDK. The app supports Android 7.0 (API 24) and
iOS 15 or later.

## Related

- **Frontend:** [bookchaowalit-website/ticket-booking-frontend](https://github.com/bookchaowalit-website/bookchaowalit-ticket-booking-frontend)
- **Portfolio:** [bookchaowalit.com](https://bookchaowalit.com)

## License

MIT
