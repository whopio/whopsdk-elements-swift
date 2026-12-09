# WhopElements

The WhopElements SDK provides a simple way to integrate Whop's features into your iOS application:

- **WhopBalanceView** - Company balance, activity and withdrawals
- **BalanceElement**, **ListElement**, **ActivityElement** - Wallet components for a company ledger
- **AddressElement** - Billing and shipping address collection
- **WhopChatView** - Real-time chat messaging
- **WhopDMsListView** - Direct messages list

For full documentation, visit [docs.whop.com](https://docs.whop.com/developer/guides/ios/installation#whopelements-embedded-chat-and-wallet).

## Install

Add `WhopElements` to your Swift Package Manager dependencies:

```swift
dependencies: [
    .package(url: "https://github.com/whopio/whopsdk-elements-swift.git", exact: "1.1.0")
]
```

## Info.plist Requirements

The SDK requires the following usage descriptions for KYC and media features:

```xml
<key>NSCameraUsageDescription</key>
<string>We use your camera to let you take photos, record videos, and ID verification.</string>
<key>NSMicrophoneUsageDescription</key>
<string>We use your microphone so you can record and share audio, and ID verification.</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>We use your photo library so you can select and share photos or videos from your library.</string>
```

On Mac Catalyst, chat message **Save image / Save video** actions and the attachment download button open the native file export dialog. The user chooses the destination (for example, Downloads); macOS manages the dialog's initial location. Sandboxed host apps need `com.apple.security.files.user-selected.read-write`. These actions do not request Photos access on Mac; iOS continues to save media to Photos.

## Authentication

The SDK supports two authentication methods depending on which features you use:

| Feature | Auth Method | Use Case |
|---------|-------------|----------|
| **WhopBalanceView** | Token Provider | Backend-generated tokens for your company |
| **BalanceElement** | Token Provider | Backend-generated tokens for your company |
| **ListElement** | Token Provider | Backend-generated tokens for your company |
| **ActivityElement** | Token Provider | Backend-generated tokens for your company |
| **AddressElement** | None | Collects an address locally; nothing is read from Whop |
| **WhopChatView** | OAuth | User authentication via Whop login |
| **WhopDMsListView** | OAuth | User authentication via Whop login |

---

## WhopBalanceView

Shows one currency balance of a company: the balance with its available, pending and reserve breakdown, the activity in that currency, and a Withdraw action that covers payout methods and identity verification. The toolbar menu switches currency when the company holds more than one, and, once the company is verified, offers "Change country" to switch the payout country and "Change account details" to reset the payout account.

### Setup

1. Generate an access token for the company from your backend using the [Create Access Token API](https://docs.whop.com/api-reference/legacy/access-tokens/create-access-token)
2. Create a token provider that returns the token
3. Configure the SDK before displaying the view
4. Push the view inside a `NavigationStack`. Its back button pops your stack.

The view reads and withdraws with the token you mint. A token created without `scoped_actions` inherits every permission of your API key. If you scope it, include `company:balance:read`, `payout:account:read`, `payout:withdrawal:read`, `payout:destination:read`, `payout:withdraw_funds`, `payout:create_destination`, `payout:update_destination`, `payout:delete_destination`, `identity:read` and `identity:write`, plus `payout:account:update` to show "Change country" and "Change account details". Adding, reconnecting and removing payout methods needs a token minted from a company API key: an app API key cannot hold those three scopes.

### Example

```swift
import SwiftUI
import WhopElements

class BalanceTokenProvider: WhopTokenProvider {
    /// Balance and the wallet components use a token linked to your company.
    /// Fetch it in your backend using https://docs.whop.com/api-reference/legacy/access-tokens/create-access-token
    func getToken() async -> WhopTokenResponse {
        let token = await fetchAccessToken()
        return WhopTokenResponse(accessToken: token)
    }
}

struct WhopBalanceExample: View {
    var body: some View {
        NavigationStack {
            NavigationLink("Balance") {
                WhopBalanceView(
                    thirdPartyClient: "My Company Name",
                    companyId: "biz_xxxxxxxx",
                    ledgerAccountId: "ldgr_xxxxxxxx"
                )
            }
        }
        .task {
            // Ideally initialize as early as possible so views don't wait
            await WhopSDK.configure(tokenProvider: BalanceTokenProvider())
        }
    }
}
```

### Parameters

| Parameter | Description |
|-----------|-------------|
| `thirdPartyClient` | Your company name, shown in the disclaimer under the activity |
| `companyId` | The Whop company ID (biz_xxx) |
| `ledgerAccountId` | The company's ledger account ID (ldgr_xxx) |
| `currency` | Currency code of the balance to show first, defaults to "usd" |

---

## WhopPayoutsView

Deprecated. Use `WhopBalanceView`, which takes the same parameters and token. `WhopPayoutsView` still shows the earlier payouts screen.

---

## Wallet Components

Three views onto a company ledger: the total-balance chart, the balance list, and the activity feed. They authenticate the same way as `WhopBalanceView`, with a company access token supplied through `WhopSDK.configure(tokenProvider:)`, and compose freely, so you can build a full balance screen or drop in a single piece.

### Example

```swift
import SwiftUI
import WhopElements

struct WalletExample: View {
    var body: some View {
        ScrollView {
            VStack(alignment: .leading, spacing: 24) {
                BalanceElement(accountId: "biz_xxxxxxxx")

                ListElement(accountId: "biz_xxxxxxxx") { balance in
                    print(balance.displayName, balance.amountUsd)
                }

                ActivityElement(accountId: "biz_xxxxxxxx") { activity in
                    print(activity.title, activity.amount)
                }
            }
            .padding(16)
        }
        .task {
            await WhopSDK.configure(tokenProvider: BalanceTokenProvider())
        }
    }
}
```

### BalanceElement

Total balance over time, with the headline value, period delta, and 1D/1W/1M/1Y/ALL range pills. Press and hold the chart to scrub; the headline follows the bucket under your finger.

| Parameter | Description |
|-----------|-------------|
| `accountId` | Whose money the view reads: a company's `biz_…` tag or a user's own `user_…` tag |
| `currency` | Currency code, defaults to "usd" |

### ListElement

The ledger's fiat and crypto balances, sorted by USD value.

| Parameter | Description |
|-----------|-------------|
| `accountId` | Whose money the view reads: a company's `biz_…` tag or a user's own `user_…` tag |
| `onBalanceSelected` | Called with the tapped `WalletBalance`. Omit it to render the list non-interactively |

### ActivityElement

The company's posted activity, paged as it scrolls. Loading, empty and error states are built in.

| Parameter | Description |
|-----------|-------------|
| `accountId` | A company's `biz_…` tag or a user's own `user_…` tag |
| `showsTitle` | Renders the "Activity" heading, defaults to `true` |
| `onActivitySelected` | Called with the tapped `WalletActivity` |

---

## AddressElement

Collects a billing or shipping address. Which fields appear, in what order, which of them are required and how the postal code is validated all follow the selected country's format: a German address asks for a postal code then a city, a Japanese one for a prefecture, an Irish one for an Eircode. The street field suggests addresses as the buyer types; picking one fills the rest. The country picker sits at the bottom, where every address form in the app already keeps it, and starts on the device's region.

It needs no token, so it renders before (or entirely without) `WhopSDK.configure`.

### Example

```swift
import SwiftUI
import WhopElements

struct AddressExample: View {
    @State private var address = AddressElementManager()

    var body: some View {
        VStack(spacing: 24) {
            AddressElement(manager: address) { snapshot in
                print(snapshot.isComplete, snapshot.address.postalCode ?? "")
            }

            Button("Continue") {
                let result = address.validate()
                guard result.isComplete else { return }
                submit(result.address)
            }
            .disabled(!address.isComplete)
        }
    }
}
```

### Parameters

| Parameter | Description |
|-----------|-------------|
| `manager` | An `AddressElementManager` to read and validate the address from outside the element |
| `layout` | `.full` (default) labels every field; `.compact` moves the labels into placeholders |
| `scope` | `.full` (default) collects the country's whole format; `.minimal` collects country and postal code only |
| `name` | `.combined` (default) one full-name field, `.split` first and last, or `.none` |
| `organization` | `.none` (default), `.name`, or `.nameWithType` for a business/individual select |
| `line2` | `.always` (default), `.toggle` to reveal it with a button, or `.never` |
| `defaultValues` | A `WhopAddress` to start from; its `country` is ISO2 and beats country detection |
| `detectCountry` | Start on the device's region, defaults to `true`. Falls back to `countryHint`, then US |
| `allowedCountries` | Restrict the country picker to these ISO2 codes |
| `countryHint` | ISO2 fallback for the country chain, e.g. derived from a checkout currency |
| `autocomplete` | Street suggestions as the buyer types, from MapKit, defaults to `true`. With it on, the city, subdivision and postal-code fields wait until the buyer leaves the street field, picks a suggestion, or taps "Enter address manually"; with it off they are all shown from the start |
| `onChange` | Called on every edit with a `WhopAddressSnapshot` |

### AddressElementManager

| Member | Description |
|--------|-------------|
| `validate()` | Validates every field, reveals the errors inline, and returns the snapshot. Never throws |
| `address` | The current `WhopAddress` |
| `isComplete` | Whether every field the selected country requires is filled and valid |
| `snapshot` | The latest `WhopAddressSnapshot`: the address, `isComplete`, and the errors |

`WhopAddress` encodes to the same JSON keys as the web `AddressElement` (`postal_code`, `first_name`, ISO2 `country`), so one payload shape works on both platforms.

---

## WhopChatView

Displays a real-time chat interface with support for different visual styles.

### Setup

1. Register your app in your company's dashboard to get an app ID: `https://whop.com/dashboard/biz_XXXXXXXXXXXXXX/developer/`
2. Inside the app you created, go to OAuth and add the required scopes: `https://whop.com/dashboard/biz_XXXXXXXXXXXXXX/developer/apps/app_XXXXXXXXXXXXXX/`
3. In the same page, add a redirect URL with your bundle ID: `com.yourapp://oauth/callback`
4. In your code, call `WhopSDK.configureWithOAuth(...)` as soon as possible

### Example

```swift
import SwiftUI
import WhopElements

struct WhopChatExample: View {
    var body: some View {
        WhopChatView(
            channelId: "chat_xxxxxxxxxxxxxxxxx",
            style: .imessage,
            onEvent: { event in
                switch event {
                case let .profileTap(username, userId):
                    print("Profile tapped: \(username), userId: \(userId)")
                case let .urlTap(url):
                    print("URL tapped: \(url)")
                case let .threadOpened(thread):
                    print("Thread opened: \(thread.parentMessageId)")
                case let .messageSent(content):
                    print("Message sent: \(content)")
                }
            }
        )
        .task {
            // Ideally initialize as early as possible so views don't wait
            await WhopSDK.configureWithOAuth(appId: "app_XXXXXXXXXXXXXX")
        }
    }
}
```

### Parameters

| Parameter | Description |
|-----------|-------------|
| `channelId` | Chat channel ID (chat_xxx) or DM feed ID (feed_xxx) |
| `deeplinkToPostId` | Optional post ID to scroll to |
| `style` | `.imessage` or `.discord` visual style |
| `onEvent` | Callback for chat events |

### Chat Events

```swift
public enum ChatEvent {
    case profileTap(username: String, userId: String) // User tapped a profile
    case urlTap(url: URL)                             // User tapped a link
    case threadOpened(WhopChatThread)                 // An automatic thread presentation opened
    case messageSent(content: String)                 // User sent a message
}
```

### Chat Styles

| Style | Description |
|-------|-------------|
| `.imessage` | Bubble-style messages (default) |
| `.discord` | Discord-style compact messages |

---

## WhopDMsListView

Displays conversations with channel, message, media, link, and file search. Message searches respect the selected company and whether community chats are shown. Support chats can be found by name; their messages are not searched.

### Navigation

Use a `NavigationStack` bound to a `NavigationPath`, and append selected channels to that same path. The SDK pushes its own search result destinations for “See all”; a typed array such as `[AppRoute]` cannot hold those destinations. Use value-based navigation for screens leading to the channel list as well, so opening a chat preserves the results screen in Back navigation.

In a tabbed app, put the `NavigationStack` inside the tab containing the channel list. Do not wrap the `TabView` in that stack.

### Example

```swift
import SwiftUI
import WhopElements

struct WhopDMsListExample: View {
    @State private var path = NavigationPath()

    var body: some View {
        NavigationStack(path: $path) {
            WhopDMsListView { event in
                switch event {
                case let .channelSelected(channel):
                    path.append(channel)
                }
            }
            .navigationTitle("Messages")
            .navigationDestination(for: DMChannel.self) { channel in
                WhopChatView(channelId: channel.id, deeplinkToPostId: channel.deeplinkToPostId, style: .imessage, channelKind: channel.kind)
                    .navigationBarTitleDisplayMode(.inline)
                    .navigationTitle(channel.name)
            }
        }
        .task {
            // Ideally initialize as early as possible so views don't wait
            await WhopSDK.configureWithOAuth(appId: "app_XXXXXXXXXXXXXX")
        }
    }
}
```

### DMChannel Properties

```swift
public struct DMChannel: Identifiable, Hashable {
    public let id: String
    public let name: String
    public let isGroup: Bool
    public let isUnread: Bool
    public let lastMessageText: String?
    public let lastMessageCreatedAt: Date
    public let isSupportTicket: Bool
}
```

---

## OAuth Authentication

For Chat and DMs features, configure OAuth at app launch. When the user navigates to an authenticated view (like Chat or DMs), the SDK automatically triggers the OAuth flow if not already authenticated.

```swift
// At app launch
await WhopSDK.configureWithOAuth(appId: "app_XXXXXXXXXXXXXX")

// Check authentication state
if WhopSDK.isAuthenticated {
    // User is logged in
}

// Manual sign in (optional - all chat components will open the OAuth flow if not authenticated)
try await WhopSDK.signIn()

// Sign out
WhopSDK.signOut()
```

### Track Authentication State

```swift
@State private var isAuthenticated = false

var body: some View {
    MyView()
        .whopAuthState($isAuthenticated)
}
```

### OAuth Setup Checklist

1. Register your app in your company's dashboard: `https://whop.com/dashboard/biz_XXXXXXXXXXXXXX/developer/`
2. Inside the app > OAuth, add the required scopes: `https://whop.com/dashboard/biz_XXXXXXXXXXXXXX/developer/apps/app_XXXXXXXXXXXXXX/`
3. Add a redirect URL with your bundle ID: `com.yourapp://oauth/callback`
4. Call `WhopSDK.configureWithOAuth(appId:)` as early as possible in your app

---

## Requirements

- iOS 18.0+ or Mac Catalyst 18.0+
- Xcode 16.4+
- Swift 6.0+ toolchain
