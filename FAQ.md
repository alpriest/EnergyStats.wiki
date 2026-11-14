## Can you add more export rates / times of day so the earnings are more accurate?
The data you see in Energy Stats is only provided by Fox for a whole hour/day/month/year and not stored within the app.

If more time periods were added in Energy Stats it would only let you see more accurate earnings when looking at the data by the hour. e.g. on the stats page for a single day the earning would be more accurate as the data is broken down by hour. However when looking at any period longer than a day the data wouldn't be accurate as the data just reports how much was consumed across the whole day/month/year. This would mean you'd see one earnings amount when looking at a single day, and a different amount when looking at other date periods.

The best solution is to use your energy suppliers' app which will be accurate, or take a monthly bill and look for the average amount you pay for a unit and enter that into Energy Stats.

## How do I show battery capacity on the power flow screen?
Tap the battery % amount to toggle between capacity and percentage.

## Why does the battery temperature not match the Fox apps?
The FoxESS app shows the lowest cell temperature whilst Energy Stats shows the BMS temperature. FoxESS do not make the lowest cell temperature available to 3rd party applications.

## Can you make the data update more frequently than every 5 minutes?
Unfortunately this is controlled by FoxESS only making data snapshots available every 5 minutes. If you want more accurate data then check out [Home Assistant](https://www.home-assistant.io) and the [FoxESS_EM plugin](https://github.com/nathanmarlor/foxess_em). Essentially this means running your own computer at home which will read the data from your inverter every second or so and store it locally. You are then bypassing FoxESS entirely.

## How can I change an inverter schedule at a specific time, e.g. to reset a schedule at the end of the day?
This can be done by using the Shortcuts app on your device. This is supplied by Apple and the steps below may vary depending on iOS version of device capability.

1) Create a schedule using Energy Stats
2) Open the Shortcuts app on your device
3) Tap the + icon at top right
4) Tap the 'new shortcut' at the top and choose a meaningful name
5) Search Actions for 'Activate inverter mode schedule'
6) Enter the name of your schedule in the 'Template name'
7) Tap Done
8) Tap on the Automations tab
9) Tap 'New automation'
10) Choose your criteria for the schedule running
11) Tap next
12) Choose the name you gave to your automation

## How can I be alerted when my inverter is offline?
This can be done by using the Shortcuts app on your device. This is supplied by Apple and the steps below may vary depending on iOS version of device capability.

1) Open the Shortcuts app on your device
1) Tap the + icon
1) Search for "Automation", "Time of Day"
1) Configure when you'd like the automation to run
1) Add more "Time Of Day" automation blocks if you want the automation to run multiple times
1) Search Actions for "Check Inverter Status", uncheck "Show When Run"
1) Search for Scripting, choose `If`
1) In the `If` block variable choose "Check Inverter Status", choose "is not" and enter "ONLINE"
1) Delete the `Else` block
1) Search for "Show notification"
1) Drag the "Show notification" between the `If` and `End If`
1) Configure the "Show notification"

It should look something like this image <img width="400" src="https://github.com/alpriest/EnergyStats/blob/main/Shortcut-Inverter-Status.png">

## Why don't the numbers on the power flow add up?
There are losses in the system which are not available on the FoxESS data feed. E.g. your inverter will use some energy to run which it may take from the Solar/battery feed. If you have greater concerns about the numbers please speak to your installer or ask on one the community or Facebook group.

## Why don't my data yield totals add up?
FoxESS don't total their data quite correctly. For example if you look at the stats on foxesscloud.com for a given day and sum the yield, then switch to monthly view and look at the same day, you will get different values. The data seen in the Energy Stats app comes directly from FoxESS hence we just report their anomaly.

## Why don't my per-string totals add up to my daily PV generation total?
The PV generation total is stored in your inverter and contains an accurate total. Fox only take string readings every 5 minutes and Energy Stats performs an integration to calculate a daily total. This means that if you have a spike in generation between the 5 minute readings that would only be captured in the inverter total.

## Why doesn't the widget update more frequently?
Widgets are not permitted to force refreshes. They instead must request refreshes on a schedule from iOS which may deny them as there is a maximum number of refreshes per day permitted. The widget is configured to request a refresh every hour to try to prevent inaccurate refreshes and you can manually refresh by tapping it. Note that any interaction counts towards 'daily refreshes' permitted by iOS and so may not function. The guaranteed way to see your SOC is to open the app.

## Could you trigger alerts? e.g. when battery level gets below a specific amount
No. This requires the data to be fetched very frequently for it to be accurate enough. See Home Assistant above as that has the capability built-in and can send alerts and trigger home automation. You could use the Shortcuts as shown above to poll your battery level and raise an alert.

## My device is offline. How do I reconnect it?
Please watch [this video](https://youtu.be/Gy8ASwQ984A) provided by Will Eccles. For more assistance please refer to the [FOX Community website](https://foxesscommunity.com/index.php) or the [Facebook](https://www.facebook.com/groups/foxessownersgroup) page.

## I've spotted a bug! What should I do?
Please email me via the settings page link and let me know as much as you can. e.g. iOS version, device and full details to recreate the issue.

## I'm a developer and would like to write a new feature
Great, i'm open for support! Please open a PR with your changes on the [GitHub repository](https://github.com/alpriest/EnergyStats)