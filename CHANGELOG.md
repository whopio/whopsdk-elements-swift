# Changelog

## [1.1.0] - 2026-12-08

### Added
- Message, media, link and file search in `WhopDMsListView`, with channels from DMs, groups and community chats in one list

### Changed
- `WhopDMsListView` pushes its own "See all" search results, so host it in a `NavigationStack` bound to a `NavigationPath` and append the selected channel to that path, as the README shows
- Stripe Terminal now resolves from `stripe/stripe-terminal-ios-spm` at exactly 6.0.0, replacing the previous fork at 5.8.0 or later

### Fixed
- The Verify identity form in `WhopBalanceView` now shows the red required asterisk on every field it needs: first name, last name, date of birth, mobile number and, for a US address, the Social Security number. Before, only the address fields were marked, so users who filled in every marked field could not continue
- Continuing with a required field empty now names that field, such as "Please enter your date of birth.", instead of "Please fill in all required fields."

## [1.0.0] - 2026-11-26

First stable release. A Swift Package Manager requirement of `from: "0.1.x"` stops below 1.0.0, so update it to `from: "1.0.0"` or `exact: "1.0.0"` to receive this and later releases.

### Added
- A top-right menu on `WhopBalanceView` with a Currency picker when the company holds more than one cash currency
- Change account details and Change country in that menu, shown once the company has a connected payout account and the token holds `payout:account:update`

### Fixed
- `WhopBalanceView` keeps showing the balance when the verification banners fail to load
- Withdraw refreshes the verification status before routing, so a verified user is no longer sent to identity verification
- A withdrawal rejected with `idempotency_key_mismatch` shows a conflict message and the next try uses a fresh key
- `WhopBalanceView` refreshes its banners and balances after verification completes

## [0.1.25] - 2026-11-24

### Added
- Automatic on-device transcripts for received voice notes on iOS and Mac Catalyst 26+

### Changed
- Chat attachments use optimized media URLs when available

### Fixed
- Staff badges in chats and user search
- Mac SDK sessions now report macOS instead of iOS

## [0.1.24] - 2026-11-20

### Added
- Option to hide thread replies in iMessage-style chats
- Chat translation on Mac

### Changed
- Redesigned Discord-style chats

### Fixed
- Chat recovery after authentication refresh

## [0.1.23] - 2026-11-19

### Added
- `WhopBalanceView` for a company ledger: one currency's balance and breakdown, its activity, and a Withdraw action with payout methods and identity verification

### Changed
- `WhopPayoutsView` is deprecated. Use `WhopBalanceView`
- `BalanceElement` and `ListElement` show a company's dollars held on-chain in its USD balance, as `WhopBalanceView` does
- Frosted UI now comes with the package as a prebuilt framework instead of a source dependency

### Fixed
- A crash when an OAuth sign-in session fails to start

## [0.1.22] - 2026-11-04

### Fixed
- Chat uploads sometimes getting stuck

## [0.1.21] - 2026-11-03

### Fixed
- Chat recovery after interrupted initial loads
- DMs sometimes staying unread
- Attachment detail controls on macOS

## [0.1.20] - 2026-09-29

### Added
- Thread-open events for automatically presented chat threads
- Host-managed navigation for nested chat threads

## [0.1.19] - 2026-09-24

### Added
- Optional chat threads with automatic or host-managed presentation
- Standalone thread views for custom chat integrations

## [0.1.18] - 2026-09-17

### Added
- Photo gallery and camera drawers in the chat attachment menu
- Draft previews in channel lists
- Pin indicators beside pinned messages

### Changed
- Simplified system message styling

### Fixed
- Chat scroll position and composer alignment when loading messages, dismissing the keyboard, and opening context menus
- Attachment uploads on unstable connections, including retries for large files
- Chat remaining blank or resetting after opening attachments on iOS 27

## [0.1.17] - 2026-08-24

### Added
- Drag and drop images, videos, and files into chat on iPad and Mac

### Fixed
- Experience chats now remain read when new messages arrive while the chat is visible
- Voice messages now request microphone access correctly on Mac Catalyst
- Frosted icons now render correctly in binary SDK apps

## [0.1.16] - 2026-08-19

### Fixed
- Chat emoji, reaction, and attachment controls now use Mac-appropriate popovers and remain open during interaction
- Message context menus on Mac now include quick reactions and notification submenus with correctly sized icons
- Chat input no longer applies mobile-only camera and software-keyboard handling on Mac

## [0.1.15] - 2026-08-13

### Added
- Mac Catalyst support for WhopElements, including chat, DMs, search, themes, and sign-in

### Fixed
- Automatic embedding of runtime frameworks and resource bundles for binary package consumers

## [0.1.14] - 2026-08-11

### Fixed
- Experience chats in `WhopDMsListView` now show and clear unread indicators correctly

## 0.1.13 - 2026-08-11

### Added
- `AddressElement` — collects a billing or shipping address on the selected country's own format: its field set and order, its required fields, its subdivision list, and its postal-code validation. Offers address suggestions on the street field, and needs no access token
- `AddressElementManager` — reads and validates an `AddressElement` from outside the view, for a submit button that has to gate on a complete address

## [0.1.12] - 2026-08-10

### Added
- `BalanceElement` — total balance over time for a company ledger, with the headline value, period delta, scrubbing, and 1D/1W/1M/1Y/ALL range pills
- `ListElement` — the fiat and crypto balances held on a company ledger, sorted by USD value
- `ActivityElement` — the posted activity feed for a company, paged as it scrolls

## [0.1.11] - 2026-08-05

### Fixed
- Chat reply input height updates
- Pull to refresh in the DMs list

## [0.1.10] - 2026-07-30

### Fixed
- Bug fixes and performance improvements

## [0.1.9] - 2026-07-27

### Fixed
- Bug fixes and performance improvements

## [0.1.8] - 2026-07-22

### Fixed
- Bug fixes and performance improvements

## [0.1.7] - 2026-07-20

### Fixed
- Send arrow contrast across custom chat themes
- DMs list rows jumping when the list first appears

## [0.1.6] - 2026-07-03

### Added
- Customizable context menus for chat messages and the DMs list — reorder, remove, replace, or add your own items and submenus via `WhopContextMenu` (`.automatic`, `.customizing`, `.replacingAll`)
- `channelKind` on `WhopChatView` to declare the channel type (direct message, group, experience, or support ticket)
- `WhopDMsListStyle` to toggle the filters and search bar in the DMs list

## [0.1.5] - 2026-07-02

### Added
- `showBackground` option on `WhopChatView`, defaulting to `true`
- Prefetching for top channels in the DMs list

### Changed
- Reduced the distributed WhopElements framework size

## [0.1.4] - 2026-06-09

### Added
- Support for showing channels in the DMs list (disabled by default)

### Fixed
- Lots of performance improvements in very active chats and scrolling

## [0.1.3] - 2026-05-13

### Added
- Quick scroll to pinned messages in chat
- Support for multi-platform chat message rendering (resizing)

### Changed
- Improved system message styling in chat

### Fixed
- Blank or clipped pinned-message skeletons in chat
- Chat cell rendering performance
- Payout verification and RMI flows
- Blocked payout file submissions and duplicate compliance banners
- Misleading instant payout and reserve restriction errors

## [0.1.2] - 2026-05-06

### Added
- Event when a message is deleted

### Fixed
- Black rectangles when deleting a message
- Top of chat showing a progress view instead of being immediate

## [0.1.1] - 2026-04-23

### Fixed
- Company scoped user profiles in subcompanies

## [0.1.0] - 2026-04-23

### Added
- Support for company scoped user profiles

## [0.0.21] - 2026-03-04

### Added
- Incremental xcframework builds with simulator/device slices

### Fixed
- Admin-only chat permissions for regular users
- Repeated SDK initialization causing cascade errors & auto-logout
- OAuth double continuation crash
- Duplicate font registration errors

## 0.0.20 - 2026-03-03

_Release yanked due to duplicated xcframework_

## [0.0.19] - 2026-02-18

### Added
- Experience tap event in chat
- OAuth prompt login and none options
- Support chats in scoped DMs
- Finance balance updates

### Fixed
- Glass toolbar lag

## [0.0.18] - 2026-02-12

### Added
- Support for search
- Theming support

### Fixed
- DMs list race condition

## [0.0.17] - 2026-02-10

### Added
- Scope DMs list with companyId
- Custom redirect URI for OAuth configuration
- Prefill OAuth tokens
- Custom empty state in DMs list

## [0.0.16] - 2026-02-03

### Added
- WhopChatView for real-time chat messaging with iMessage and Discord styles
- WhopDMsListView for direct messages list
- OAuth authentication support for chat features
- whopAuthState view modifier for tracking authentication state

### Changed
- Updated README with documentation for all SDK features

## 0.0.15 - 2026-02-03

_Release yanked due to missing dependencies_

## [0.0.14] - 2025-12-17

### Added
- support for canadian eTransfers

### Changed
- keychain access groups

## [0.0.13] - 2025-12-16

### Added
- ability to restart KYC

### Changed
- improved keyboard navigation

## [0.0.12] - 2025-12-12

### Changed
- removed conditional dependencies

## [0.0.11] - 2025-12-10

### Added
- adding markup fees to withdrawal details

### Changed
- updated KYC UX (navigation, input masking)

## [0.0.10] - 2025-12-03

### Changed
- updated KYC with phone number field
- updated RMI for iOS 26

## [0.0.9] - 2025-12-02

### Changed
- initial loading state
- improved UI for iOS 26

### Fixed
- cut off copy in change account sheet
- initialize custom fonts
- glitchy menu picker in withdrawal sheet

## [0.0.8] - 2025-12-01

### Fixed
- prevent cumulative fees when filtering payout destinations

## [0.0.7] - 2025-11-14

### Added
- allow resetting ledger account and restart KYC
- show minimum withdrawals
- set third party name

### Fixed
- refresh ledger after withdrawal
- keep withdrawal amount when switching methods

## [0.0.6] - 2025-11-12

### Changed
- limit debugging output

### Fixed
- ledger account status not properly fetched

## [0.0.5] - 2025-11-12

### Changed
- updated SDK authentication

## [0.0.4] - 2025-11-06

### Added
- added token refresh

### Changed
- updated UI
- updated README with SPM instructions

### Fixed
- add missing bundles for device slice

## [0.0.3] - 2025-11-05

### Fixed
- add missing bundles for device slice

## 0.0.2 - 2025-11-05

_Release yanked due to github error_

## [0.0.1] - 2025-11-05

_Initial release._

[1.1.0]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/1.1.0
[1.0.0]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/1.0.0
[0.1.25]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.25
[0.1.24]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.24
[0.1.23]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.23
[0.1.22]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.22
[0.1.21]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.21
[0.1.20]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.20
[0.1.19]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.19
[0.1.18]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.18
[0.1.17]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.17
[0.1.16]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.16
[0.1.15]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.15
[0.1.14]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.14
[0.1.12]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.12
[0.1.11]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.11
[0.1.10]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.10
[0.1.9]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.9
[0.1.8]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.8
[0.1.7]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.7
[0.1.6]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.6
[0.1.5]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.5
[0.1.4]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.4
[0.1.3]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.3
[0.1.2]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.2
[0.1.1]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.1
[0.1.0]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.1.0
[0.0.21]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.21
[0.0.19]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.19
[0.0.18]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.18
[0.0.17]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.17
[0.0.16]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.16
[0.0.14]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.14
[0.0.13]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.13
[0.0.12]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.12
[0.0.11]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.11
[0.0.10]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.10
[0.0.9]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.9
[0.0.8]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.8
[0.0.7]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.7
[0.0.6]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.6
[0.0.5]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.5
[0.0.4]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.4
[0.0.3]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.3
[0.0.1]: https://github.com/whopio/whopsdk-elements-swift/releases/tag/0.0.1
