## Can you make the data update more frequently than every 5 minutes?
Unfortunately this is controlled by FoxESS only making data snapshots available every 5 minutes. If you want more accurate data then check out [Home Assistant](https://www.home-assistant.io) and the [FoxESS_EM plugin](https://github.com/nathanmarlor/foxess_em). Essentially this means running your own computer at home which will read the data from your inverter every second or so and store it locally. You are then bypassing FoxESS entirely.

## Why don't the numbers on the power flow add up?
There are losses in the system which are not available on the FoxESS data feed. E.g. your inverter will use some energy to run which it may take from the Solar/battery feed. If you have greater concerns about the numbers please speak to your installer or ask on one the community or Facebook group.

## Why don't my data yield totals add up?
FoxESS don't total their data correctly so it shows in the app. For example if you look at the stats on foxesscloud.com for a given day and sum the yield, then switch to monthly view and look at the same day, you will get different values. The data seen in the Energy Stats app comes directly from FoxESS hence we just report their anomaly.

## Why doesn't the widget update more frequently?
Widgets are not permitted to force refreshes. They instead must request refreshes on a schedule from iOS which may deny them as there is a maximum number of refreshes per day permitted. The widget is configured to request a refresh every hour to try to prevent inaccurate refreshes and you can manually refresh by tapping it. Note that any interaction counts towards 'daily refreshes' permitted by iOS and so may not function. The guaranteed way to see your SOC is to open the app.

## Could you trigger alerts? e.g. when battery level gets below a specific amount
No. This requires the data to be fetched very frequently for it to be accurate enough. See Home Assistant above as that has the capability built-in and can send alerts and trigger home automation.

## My device is offline. How do I reconnect it?
Please watch [this video](https://youtu.be/Gy8ASwQ984A) provided by Will Eccles. For more assistance please refer to the [FOX Community website](https://foxesscommunity.com/index.php) or the [Facebook](https://www.facebook.com/groups/foxessownersgroup) page.

## I've spotted a bug! What should I do?
Please email me via the settings page link and let me know as much as you can. e.g. iOS version, device and full details to recreate the issue.

## What new features are on your TODO list already?
Here's a non-exhaustive list:

- Deleting parameter groups
- Update to the public APIs from FoxESS

All these features have to be implemented on both iOS and Android so they can take a little while.

## I'm a developer and would like to write a new feature
Great, i'm open for support! Please open a PR with your changes on the [GitHub repository](https://github.com/alpriest/EnergyStats)