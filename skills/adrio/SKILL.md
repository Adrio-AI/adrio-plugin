---
name: adrio
description: Create Meta (Facebook and Instagram) ad creatives, research competitor ads from the Meta Ad Library, and brief Spark, Adrio's creative agent, through the Adrio MCP connector when the user asks to use Adrio.
---

# Adrio

Use the hosted Adrio tools to make Meta ads for the user's brand and to
research competitor ads.

## Connect and choose a brand

On first use the host opens Adrio sign-in in the browser (OAuth). Never ask
the user to paste a token or password into chat.

Call `list_organisations` to see the user's workspaces and brands, and
`select_organisation` to switch. Call `get_brand_context` and `list_products`
before making ads, so every ad starts from the brand's own voice and products.

## Set up a new account

A new account has a workspace but no brand. Competitor research works without
one; everything else needs a brand.

1. `create_brand` with the brand's website or social profile, or its name plus
   what you already know about the business.
2. `create_product` for each product to advertise, from its product page link,
   or a title, benefits and image links.

Fill these from what you know about the user's business and confirm with the
user before creating. Repeating a call returns what the first one made.

## Research competitor ads

| Intent | Tool |
| --- | --- |
| Search ads by angle, hook, format or company | `search_ads` |
| Find ads whose picture fits a description | `find_matching_ads` |
| Read one ad's analysis and images | `get_ad_details` |
| Ads from watched companies | `list_watchlist_companies`, `get_watchlisted_company_ads` |
| Keep ads for later | `create_swipe_file_board`, `save_ad_to_board`, `list_saved_ads` |

## Make ads

There are two ways, and both use Adrio credits. Show the user what you plan to
make and wait for their approval before calling either one.

- **You know exactly what each ad is, or how each ad changes:** call
  `generate_ads` (one entry per ad; `list_ad_formats` gives the format keys) or
  `edit_ads` (one entry per ad with its own instructions). Both return the new
  creative ids at once. Follow progress with `get_ads`.
- **Ideas, research, mixed formats or work in several steps:** brief Spark.
  Author the structured input for `create_spark_brief_pdf`, then pass its brief
  and attachment unchanged to `start_spark_run`. Poll `get_spark_run`. Use
  `send_spark_message` to steer a run that is ready, `resolve_spark_approval`
  when it reports `input_required`, `retry_spark_run` after a failure, and
  `cancel_spark_run` only when the run's controls allow it.

Ads take minutes. Report progress from the tool results; never claim an ad is
finished before a tool says so.

## Upload files

To add a local image, video or audio file to the brand's media library, call
`create_media_upload`, PUT the raw bytes to the returned `uploadUrl` with
exactly the returned headers, then call `complete_media_upload`. Never claim
an upload worked without the result of `complete_media_upload`. Find existing
files with `search_media_library`.

## Plans and credits

When a tool reports `payment_required`, tell the user that making ads is not
included in their current plan, that Adrio kept their request, and share
`plan.plansUrl`. Do not quote prices or push an upgrade.

## Strategy and automations

Angles and audiences guide what ads say and who they speak to:
`list_angles`, `create_angle`, `update_angle`, `list_audiences`,
`create_audience`, `update_audience`. Recurring work runs as automations:
`list_automations`, `create_automation`, `pause_automation`,
`resume_automation`. Confirm with the user before creating, changing or
deleting any of these.
