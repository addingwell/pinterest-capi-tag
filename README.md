# Pinterest Conversions API Tag for Google Tag Manager (server-side)

A server-side GTM tag by [Addingwell](https://www.addingwell.com/) that sends web events to the **Pinterest Conversions API (CAPI)** and can also fire the **Pinterest Tag** from the same tag, with automatic event deduplication.

![Overview: the website's GA4 hits reach the GA4 client on the GTM server, which passes the event data to the Pinterest CAPI tag; the tag sends the event server-to-server to the Pinterest Conversions API and, when Pinterest accepts it and Send Pixel Request is checked, tells the browser to send the Pinterest Tag request with the same event_id so Pinterest counts the event once](./overview.svg)

With one tag you get:

- Server-to-server events to Pinterest, which ad blockers and browser restrictions can't stop.
- An optional Pinterest Tag call sent back through the browser, so you can remove the Pinterest SDK (`pintrk`) from your site.
- A shared `event_id` for both calls, so Pinterest counts each event once.
- The Pinterest click ID (`epik`) kept in a first-party cookie and sent with every event.

## Table of contents

- [Why use Pinterest CAPI](#why-use-pinterest-capi)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Event mapping](#event-mapping)
- [Data sent to Pinterest](#data-sent-to-pinterest)
- [Deduplication and cookies](#deduplication-and-cookies)
- [Testing and debugging](#testing-and-debugging)
- [Support](#support)
- [License](#license)

## Why use Pinterest CAPI

The Pinterest Tag alone loses data to ad blockers, Intelligent Tracking Prevention and the decline of third-party cookies. Pinterest recommends sending events through both the Conversions API and the Pinterest Tag. This tag does both from your tagging server.

Read the full guide: [Pinterest CAPI: boost your ad conversion tracking](https://docs.addingwell.com/en/pinterest-capi#pinterest-capi-boost-your-ad-conversion-tracking).

## How it works

The tag reads the event data that the **GA4 client** builds on your tagging server. It turns that data into a Pinterest event and sends it to the Conversions API. If **Send Pixel Request** is checked and Pinterest accepts the event, the tag also asks the browser to call the Pinterest Tag with the same `event_id`.

The Pinterest Tag call is only sent for the **Web** action source, and never in test mode.

> The tag works with the **GA4 client** only.

## Requirements

- A server-side GTM container that receives GA4 hits (for example hosted by [Addingwell](https://www.addingwell.com/)).
- A Pinterest **Advertiser ID** (it starts with `549`), a **Conversions API access token**, and a **Pinterest Tag ID**, from [Pinterest Ads Manager](https://ads.pinterest.com/).
- If you check **Send Pixel Request**, remove every other Pinterest Tag setup (code on the site or a tag in GTM web). Otherwise events are sent twice.

## Installation

1. Download [`template.tpl`](template.tpl).
2. In your server container, go to **Templates → Tag Templates → New**.
3. Open the menu (⋮), choose **Import**, and select `template.tpl`.
4. Save the template, then create a tag from it.

Step-by-step guide: [Pinterest CAPI tag set-up](https://docs.addingwell.com/en/pinterest-capi#pinterest-capi-tag-set-up).

## Configuration

| Field | Required | Description |
| --- | --- | --- |
| **Event Name Setup Method** | Yes | **Inherit from client** maps GA4 event names to Pinterest events (see [Event mapping](#event-mapping)). **Standard** lets you pick one of the 22 Pinterest standard events. **Custom** lets you type an event name. |
| **Action Source** | Yes | Where the event happened: **Web** (default), **Offline**, **App iOS** or **App Android**. The IP address, user agent, page URL and the Pinterest Tag call are only sent for **Web**. |
| **Pinterest Advertiser ID** | Yes | Your ad account ID, `549` followed by 9 digits. |
| **API Access Token** | Yes | Conversions API access token, generated in Pinterest Ads Manager. |
| **Send Pixel Request** | No | Also sends the event to the Pinterest Tag through the browser, with deduplication handled for you. Checked by default. |
| **Pinterest Tag ID** | Yes | The ID of your Pinterest Tag, used for the browser call. Find it in [Conversion tags](https://ads.pinterest.com/conversion_tags/). |
| **Test request** | No | **Yes** sends the event with `?test=true`: Pinterest checks it and answers as usual, but doesn't record it. No Pinterest Tag call is sent. You can select a variable that returns `true` or `false` instead, for example based on preview mode. |
| **Events not accepted by the API** | No | What to do with an incoming event name that has no mapping and isn't a Pinterest standard event. **Send as is if valid** (default) keeps names made of letters, digits, `_` and `-` and sends the others as `custom`. **Send as is** sends every name unchanged. **Always send as custom** sends them all as `custom`. |
| **Use the original event time** | No | Uses the incoming event's timestamp (`event_time`, `event_timestamp` or `timestamp`, in seconds or milliseconds) instead of the time the server received it, when it's less than 7 days old and not in the future. |
| **Server Event Data Override** | No | Sets or replaces top-level event fields (for example `event_id`, `event_time`, `opt_out`, `language`). |
| **Items Data** | No | Tells the tag which item keys to read for the product ID, price and quantity when your `items` don't use the GA4 names (`item_id`, `price`, `quantity`). |
| **User Data** | No | Sets or replaces fields in `user_data` (for example `em`, `ph`, `external_id`). Personal data is normalized and hashed automatically. |
| **Custom Data** | No | Sets or replaces fields in `custom_data` (for example `value`, `currency`, `order_id`). These values are also sent to the Pinterest Tag. |
| **Override Event Mapping** | No | Maps an incoming event name to a Pinterest API event name, and optionally to a Pinterest Tag event name. When the Tag name is empty, the default one is used. The Tag name applies to every event sent with that API name. |

## Event mapping

With **Inherit from client**, incoming event names become these Pinterest events. Names are matched without regard to case or surrounding spaces.

| Incoming event | Pinterest API event | Pinterest Tag event |
| --- | --- | --- |
| `page_view`, `gtm.dom` | `page_visit` | `PageVisit` |
| `view_item`, `select_item`, `select_promotion`, `view_promotion` | `view_content` | `ViewContent` |
| `view_item_list` | `view_category` | `ViewCategory` |
| `search` | `search` | `Search` |
| `add_to_cart` | `add_to_cart` | `AddToCart` |
| `add_to_wishlist` | `add_to_wishlist` | `AddToWishList` |
| `begin_checkout`, `add_shipping_info` | `initiate_checkout` | `InitiateCheckout` |
| `add_payment_info` | `add_payment_info` | `AddPaymentInfo` |
| `purchase` | `checkout` | `Checkout` |
| `generate_lead` | `lead` | `Lead` |
| `sign_up` | `signup` | `Signup` |
| `remove_from_cart`, `view_cart`, `refund` | `custom` | `Custom` |

A few other names are also recognized: `pageview`, `addtocart`, `buy`, `pay`, `payment`, `completeregistration`, `viewcategory`, `viewcontent`, `watchvideo`.

An incoming name that is already a Pinterest standard event (for example `contact`, `subscribe`, `start_trial`, `submit_application`) is sent as is, in lowercase. Any other name follows the **Events not accepted by the API** setting.

## Data sent to Pinterest

### Event

| Pinterest field | Taken from |
| --- | --- |
| `event_name` | See [Event mapping](#event-mapping) |
| `action_source` | **Action Source** setting, `web` by default |
| `event_time` | The current time, or the incoming event's time with **Use the original event time** |
| `event_id` | `event_id`, or a generated ID |
| `event_source_url` | `page_location` (Web only) |
| `partner_name` | `ss-addingwell` |

### User data

| Pinterest field | Taken from | Hashed |
| --- | --- | --- |
| `em` | `user_data.email_address`, `user_data.sha256_email_address` or `user_data.email` | Yes |
| `ph` | `user_data.phone_number` or `user_data.sha256_phone_number` | Yes |
| `ge` | `user_data.gender` | Yes |
| `db` | `user_data.db` | Yes |
| `fn`, `ln` | `user_data.address.first_name`, `last_name` (or their `sha256_` versions) | Yes |
| `ct`, `st`, `zp`, `country` | `user_data.address.city`, `region`, `postal_code`, `country` | Yes |
| `external_id` | `user_id` | Yes |
| `hashed_maids` | `hashed_maids` | Yes |
| `click_id` | `_epik` cookie, `click_id`, or `epik` in the page URL (see below) | No |
| `client_ip_address` | `ip_override` (Web only) | No |
| `client_user_agent` | `user_agent` (Web only) | No |

Before hashing, values are trimmed, lowercased and normalized the way Pinterest expects:

- **`ph`**: digits only, without leading zeros. Anything after a letter (an extension such as `ext 5`) is dropped. Send numbers in international format, with the country code.
- **`ge`**: `female` / `woman` become `f`, `male` / `man` become `m`, non-binary values become `n`.
- **`db`**: year-first dates (`YYYY-MM-DD`, `YYYY/MM/DD`, `YYYY.MM.DD`) become `YYYYMMDD`.
- **`ct`, `country`**: spaces and punctuation removed.
- **`st`**: US state names become their two-letter code (`New York` → `ny`). Other values lose spaces and punctuation.
- **`zp`**: spaces and punctuation removed. A 9-digit US ZIP+4 is cut to 5 digits.

Values are then hashed with SHA-256. Values that already look like a SHA-256 hash are sent as they are, in lowercase. A list of values is hashed one by one. A value that is empty after normalization is not sent. When `user_data.address` is an array, the first address is used.

### Custom data

| Pinterest field | Taken from |
| --- | --- |
| `value` | `value`, or the sum of `price × quantity` over `items` |
| `currency` | `currency`, or the first item's `currency` |
| `order_id` | `transaction_id` |
| `contents` | `items` as `{id, item_price, quantity, item_name, item_category, item_brand}` |
| `content_ids` | IDs of all `items` |
| `content_name`, `content_category`, `content_brand` | `item_name`, `item_category`, `item_brand`, only when there is a single item |
| `num_items` | Total quantity of `items` (an item without a quantity counts as 1) |
| `search_string` | `search_term` |

Empty values are removed before sending.

### Pinterest Tag call

The browser call to `ct.pinterest.com/v3` carries the Pinterest Tag event name, your Tag ID, `ed[event_id]`, the event data (`value`, `order_quantity`, `currency`, `order_id`, `search_query` and one `line_items` entry per item), the hashed user data and the `epik` click ID, the page and referrer URLs, the screen size and the browser's client hints.

## Deduplication and cookies

- **`_epik`** is read from the cookie or from `click_id` in the event data. If the page URL has an `epik` parameter, it takes priority.
- The tag sets `_epik` as a first-party cookie on your domain, valid for one year.
- With **Send Pixel Request** checked, the Conversions API call and the Pinterest Tag call share the same `event_id`, so Pinterest keeps only one of them.

## Testing and debugging

1. After importing, open the template and run its tests in the **Tests** tab.
2. Set **Test request** to **Yes** in the tag, or select a variable that returns `true` in preview mode.
3. Open **Preview** in your server container and trigger events on your site.
4. Check the API response in the **Outgoing HTTP requests** of each event.

In Preview and debug mode, the tag logs each request and response to the console (see the **Console** tab).

Test requests aren't recorded by Pinterest and send no Pinterest Tag call. To check the Pinterest Tag call, send real events and look for `ct.pinterest.com` in your browser's network tab.

Guide: [Check received data](https://docs.addingwell.com/en/pinterest-capi#check-received-data).

## Support

Open an issue on GitHub or contact us at support@addingwell.com.

## License

Developed and maintained by [Addingwell](https://www.addingwell.com/) under the [Apache 2.0 license](LICENSE).
