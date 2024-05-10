# Introduction

In this workspace you can track your dividend payments. Once shares have been created, you can assign purchases, sales and dividend payments to them. The dashboard then shows you information about the entire portfolio. This includes the capital tied in the portfolio, the total dividend payments (gross and net) and the payments per year. In addition to the realized profits and losses, two other key figures are displayed:
* Return on tied capital over the last 12 months: ROTC (12 months)
* Yield on cost over the last 12 months: YOC (12 months)

### Tied capital

This value indicates the capital tied up in this portfolio. The tied capital is calculated from the difference between all purchases and sales of all shares. For example, if two pieces of a share are purchased for €100 each, the tied capital in this share is €200. If the price of the share increases to €150 and one of the two is sold, then the capital tied up in this share is €200 - €150 = €50. The tied capital of the portfolio is then the sum of the tied capital across all shares in the portfolio.

### ROTC (12 months)

For the ROTC of the portfolio, the sum of all estimated dividend payments for the next 12 months of the entire portfolio is first calculated. The dividends paid in the last 12 months are used as an estimate of future dividend payments. This value is divided by the tied capital. It therefore indicates how interest is paid on the tied capital based on the estimated dividend payments for the next year. It should be noted that these payments can of course change in the future. This value is calculated for each share individually and for the entire portfolio.

### YOC (12 months)

For the YOC, the personal entry price of each share in the portfolio is calculated first. For this purpose, each piece is assigned its individual purchase price according to the FIFO principle. By adding them up, this results in the purchase price for the number of shares owned. The personal entry price is then the price at which you would have to buy this number of shares in order to get the same total purchase price.
Example:
* Purchase of 20 pieces of share A at a price of €5
* Purchase of 10 pieces of share A at a price of €20
* This means that you have 30 pieces in your portfolio for a total price of €300
* The personal entry price is therefore €10, as you would have to buy the 30 pieces at a price of €10 each to get a total price of €300

For the YOC of each share, all dividend payments (per unit) from the last 12 months of the corresponding share are added up and divided by the personal entry price. This indicates the personal dividend yield and is an indicator of how good - in the sense of inflow of money - you bought your shares. Gains or losses from the sale of shares are not taken into account here.

For the YOC of the portfolio, the sum of all estimated dividend payments for the next 12 months of the entire portfolio is first calculated. As for the ROTC, the dividends paid in the last 12 months are used as an estimate of future dividend payments. This value is divided by the purchase price of the entire portfolio. The purchase price is determined by the sum of all entry costs of all shares (personal entry price multiplied by the number of shares). The YOC of the portfolio is an indicator of the current personal dividend yield of the entire portfolio, based on the dividend payments from the last year.

# Manaul

The user interface is divided into four main areas (marked in the screenshot below).

<img src="https://github.com/dibysn/savings_plan/blob/main/misc/workarea_dividend_tracker_screenshot_01.png" width="800">

<ins>Area 1</ins>\
In this area, new shares and new bookings can be created using the following dialogs.

<img src="https://github.com/dibysn/savings_plan/blob/main/misc/workarea_dividend_tracker_screenshot_02.png" width="300"><br>

<img src="https://github.com/dibysn/savings_plan/blob/main/misc/workarea_dividend_tracker_screenshot_03.png" width="300">

<ins>Area 2</ins>\
Using the tabs displayed, you can switch between the dashboard and the tabular representations of all shares and all bookings.

<ins>Area 3</ins>\
The most important key figures of the portfolio are shown in the upper area of ​​the dashboard.

<ins>Area 4</ins>\
The annual income is displayed graphically in the lower area of ​​the dashboard.