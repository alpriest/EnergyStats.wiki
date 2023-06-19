Frequently Asked Questions

# Can you make the data update more frequently than every 5 minutes?
Unfortunately this is controlled by FoxESS only making data snapshots available every 5 minutes. If you want more accurate data then check out [Home Assistant](https://www.home-assistant.io) and the [FoxESS_EM plugin](https://github.com/nathanmarlor/foxess_em). Essentially this means running your own computer at home which will read the data from your inverter every second or so and store it locally. You are then bypassing FoxESS entirely.

# Why don't my data yield totals add up?
FoxESS don't total their data correctly so it shows in the app. For example if you look at the stats on foxesscloud.com for a given day and sum the yield, then switch to monthly view and look at the same day, you will get different values. The data seen in the Energy Stats app comes directly from FoxESS hence we just report their anomaly.

# Could you build a Widget?
No. I've investigated this however Apple don't permit widgets to load frequently enough. As described in [this article](https://developer.apple.com/documentation/widgetkit/keeping-a-widget-up-to-date) a widget is permitted approximately 40-70 refreshes per day based on rules iOS determines. This means the data could be 30 minutes old, or worse.

# Could you trigger alerts? e.g. when battery level gets below a specific amount
No. This requires the data to be fetched very frequently for it to be accurate enough. See Home Assistant above as that has the capability built-in and can send alerts and trigger home automation.