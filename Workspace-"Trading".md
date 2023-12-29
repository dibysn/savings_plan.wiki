# Introduction

In this workspace you can create and maintain a trading portfolio. The 6% rule and the 2% rule are used as a basis for risk management (2% and 6% are customizable):

* In total, the risk of all open trades should not exceed 6% of the overall portfolio value.
* The risk of each individual open trade should not exceed 2% of the overall portfolio value.

Trades are divided into active trades and simulation trades. Only active trades are used to calculate the 6% rule. Simulation trades can be used to prepare trades before you actively place them.

# Manual

The user interface is divided into five areas (marked in the screenshot below).

<img src="https://github.com/dibysn/savings_plan/blob/main/misc/workarea_trading_screenshot_01.png" width="800">

<ins>Area 1</ins>\
In this area, the settings for the entire portfolio can be adjusted (initial deposit, 6% rule and 2% rule).

<ins>Area 2</ins>\
New trades can be created using the following dialog. The drop-down menu is used to select whether it is an active trade or a simulation trade.

<img src="https://github.com/dibysn/savings_plan/blob/main/misc/workarea_trading_screenshot_02.png" width="300">

The columns of the tables (see area 4 and area 5) can be adjusted using the following dialog. Columns to be displayed and their order can be adjusted using drag and drop.

<img src="https://github.com/dibysn/savings_plan/blob/main/misc/workarea_trading_screenshot_03.png" width="350">

<ins>Area 3</ins>\
The current value of the portfolio is displayed in this area. All profits generated are added to the initial portfolio value and all losses are deducted. In addition, the part of the 6% rule that is still available is displayed.

<ins>Area 4</ins>\
All active trades are displayed in this table. Trades can be adjusted or deleted using the buttons "Edit..." and "Delete...".

<ins>Area 5</ins>\
All simulation trades are displayed in this table. Trades can be adjusted or deleted using the buttons "Edit..." and "Delete...". The size of the tables can be adjusted using the handle between the tables.