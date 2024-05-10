# Introduction
In this workspace you can simulate the performance of a savings/investment plan.
The aim of this workspace is to calculate what amounts you have to invest each month in order to be able to withdraw a predetermined monthly amount when you retire.

The simulation is based on the following input parameters:
* Your current age.
* Your retirement age.
* Your expected age.
* The expected yearly rate of return for your investment.
* The expected yearly rate of inflation.
* Your tax rate (based on the German tax system).
* Your initial investment at the beginning of your savings plan.
* The amount of money you want to withdraw monthly after the savings phase has finished.

For more information see section [Background calculations](#background-calculations).

# Manual

The user interface is divided into two areas (marked in the screenshot below).

<img src="https://github.com/dibysn/savings_plan/blob/main/misc/workarea_savings_simulation_screenshot_01.png" width="800">

<ins>Area 1</ins>\
The input data for the simulation are entered in this area. You can also enter a note if, for example, you manage more than one simulation.

<ins>Area 2</ins>\
The calculated simulation is displayed in this area. In the upper area you can see the performance of the investment as a bar chart.
If you move the mouse over the individual bars, the corresponding values ​​for the individual years are displayed. In the lower area you can see the real withdrawal amount (monthly and yearly) on the left side. This is created by compounding the entered inflation rate. On the right side you can see the target amount as well as the annual and monthly savings rates.\
If you invest this amount monthly in the investment, you will reach the target amount after the specified time. This is based on the assumption that entered rate of return and rate of inflation are correct.

> Note:\
This tool does not simulate the dissaving phase. The loss in value due to inflation after the savings phase is therefore not taken into account.

# Background calculations

Interest on the amounts saved is calculated according to the following scheme.\
We use the following notation:
* $r$  : Expected yearly rate of return.
* $S_0$ : Invested money at the beginning of the savings phase.
* $S_1$ : Invested money after the first year.
* $S_2$ : Invested money after the second year.
* ...
* $M_0$ : Total value of the investment at the beginning of the savings phase.
* $M_1$ : Total value of the investment after the first year.
* $M_2$ : Total value of the investment after the second year.
* ...

Each investment amount then earns interest at the end of the year.\
The value of the investment with compound interest is then calculated as follows.

Total amount at the beginning (after 0 years):\
$M_0=S_0$

Total amount after 1 year:\
$M_1=S_0(1+r)+S_1$

Total amount after 2 years:\
$M_2=S_0(1+r)^2+S_1(1+r)+S_2$

Total amount after 3 years:\
$M_3=S_0(1+r)^3+S_1(1+r)^2+S_2(1+r)+S_3$