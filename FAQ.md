## Can you make the data update more frequently than every 5 minutes?
Unfortunately this is controlled by FoxESS only making data snapshots available every 5 minutes. If you want more accurate data then check out [Home Assistant](https://www.home-assistant.io) and the [FoxESS_EM plugin](https://github.com/nathanmarlor/foxess_em). Essentially this means running your own computer at home which will read the data from your inverter every second or so and store it locally. You are then bypassing FoxESS entirely.

## Why don't my data yield totals add up?
FoxESS don't total their data correctly so it shows in the app. For example if you look at the stats on foxesscloud.com for a given day and sum the yield, then switch to monthly view and look at the same day, you will get different values. The data seen in the Energy Stats app comes directly from FoxESS hence we just report their anomaly.

## Could you build a Widget?
No. I've investigated this however Apple don't permit widgets to load frequently enough. As described in [this article](https://developer.apple.com/documentation/widgetkit/keeping-a-widget-up-to-date) a widget is permitted approximately 40-70 refreshes per day based on rules iOS determines. This means the data could be 30 minutes old, or worse.

## Could you build Siri/Shortcuts integration?
Yes! The app supports a [Shortcut](https://support.apple.com/en-gb/guide/shortcuts/welcome/ios) for checking your battery SOC, and also ask Siri to "Check my battery storage SOC" to hear it spoken to you. More integrations coming.

## Could you trigger alerts? e.g. when battery level gets below a specific amount
No. This requires the data to be fetched very frequently for it to be accurate enough. See Home Assistant above as that has the capability built-in and can send alerts and trigger home automation.

## I've spotted a bug! What should I do?
Please email me via the settings page link and let me know as much as you can. e.g. iOS version, device and full details to recreate the issue.

## I've got an idea for a new feature
Most of the features in the app have come from user suggestions so please email me via the settings page link and I can add it to my list if it's possible.

## What new features are on your TODO list already?
Here's a non-exhaustive list:

- Graphs grouped by unit
- Additional summaries on the Home Screen
- Custom earnings calculations
- Support for power users (ie those with more than 10 devices)
- Sticky and custom parameter property sets 

All these features have to be implemented on both iOS and Android so they can take a little while.

## I'm a developer and would like to write a new feature
Great, i'm open for support! Please open a PR with your changes on the [GitHub repository](https://github.com/alpriest/EnergyStats)

## I'm a designer and would to like to improve your designs
Great - i'm not a designer so would love any help! Please get in touch via the settings page link.