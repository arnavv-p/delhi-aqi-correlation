# Delhi-aqi-correlation
during peak pollution time in Delhi, India, how does the demand for related goods change ?
# Does Delhi's pollution change what people search for ???

Method: hourly PM2.5 averaged by month and matched with monthly Google Trends data for Delhi, 2023–2025.

![Chart](chart.png)

## Findings
- Nov–Jan PM2.5 averaged about 111 µg/m³, roughly double the 57 of Feb–Oct. Air purifier search interest was about 9 times higher (26 vs 3).
- Purifier searches peak in November and then drop, even when pollution stays high. January 2025: PM2.5 about 125, search score 4. November 2025: PM2.5 about 102, score 100.
- All four searches move moderately with PM2.5 (correlation 0.46 to 0.56). This shows a link, not proof that pollution causes it; winter illness also affects cough syrup and inhalers.

## Suggestions
- Sellers should have purifier stock and ads ready by mid-October, before the November spike.
- Don't expect January pollution to bring the same interest as November; test lower ad spend or different messaging then.

Limits: Google Trends shows relative search interest, not sales. Only 36 months. N95 mask and inhaler scores are very small, so treat them with caution.

Tools: Mostly MS Excel. Built with AI assistance for python scripts.

