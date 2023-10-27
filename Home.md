# Introduction
With this application you can simulate the performance of a savings/investment plan.
The aim of this tool is to calculate what amounts you have to invest each month in order to be able to withdraw a predetermined monthly amount when you retire.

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

The user interface is divided into three areas (marked in the screenshot below).

![savings_plan_areas](https://github.com/dibysn/savings_plan/blob/main/misc/savings_plan_screenshot_02.png)

<ins>Area 1</ins>\
The following functions can be performed in this area:
* Show/hide the input form.
* Creating a new simulation.
* Open an existing simulation.
* Save the current simulation.

<ins>Area 2</ins>\
The input data for the simulation are entered in this area. You can also enter a note if, for example, you manage more than one simulation.

<ins>Area 3</ins>\
The calculated simulation is displayed in this area. In the upper area you can see the performance of the investment as a bar chart.
If you move the mouse over the individual bars, the corresponding values ​​for the individual years are displayed. In the lower area you can see the real withdrawal amount (monthly and yearly) on the left side. This is created by compounding the entered inflation rate. On the right side you can see the target amount as well as the annual and monthly savings rates.\
If you invest this amount monthly in the investment, you will reach the target amount after the specified time. This is based on the assumption that entered rate of return and rate of inflation are correct.

> Note:\
This tool does not simulate the dissaving phase. The loss in value due to inflation after the savings phase is therefore not taken into account.

<ins>Area 4</ins>\
In this area different workspaces can be selected. Currently there is only one workspace, more are still under development.

# Background calculations

Interest on the amounts saved is calculated according to the following scheme.\
We use the following notation:
* ![r]  : Expected yearly rate of return.
* ![S0] : Invested money at the beginning of the savings phase.
* ![S1] : Invested money after the first year.
* ![S2] : Invested money after the second year.
* ...
* ![M0] : Total value of the investment at the beginning of the savings phase.
* ![M1] : Total value of the investment after the first year.
* ![M2] : Total value of the investment after the second year.
* ...

Each investment amount then earns interest at the end of the year.\
The value of the investment with compound interest is then calculated as follows.

Total amount at the beginning (after 0 years):\
![M0Sr]

Total amount after 1 year:\
![M1Sr]

Total amount after 2 years:\
![M2Sr]

Total amount after 3 years:\
![M3Sr]

[r]: https://chart.apis.google.com/chart?cht=tx&chl=r
[S0]: https://chart.apis.google.com/chart?cht=tx&chl=S_0
[S1]: https://chart.apis.google.com/chart?cht=tx&chl=S_1
[S2]: https://chart.apis.google.com/chart?cht=tx&chl=S_2
[M0]: https://chart.apis.google.com/chart?cht=tx&chl=M_0
[M1]: https://chart.apis.google.com/chart?cht=tx&chl=M_1
[M2]: https://chart.apis.google.com/chart?cht=tx&chl=M_2
[M0Sr]: https://chart.apis.google.com/chart?cht=tx&chl=M_0=S_0
[M1Sr]: https://chart.apis.google.com/chart?cht=tx&chl=M_1=S_0(1%2br)%2bS_1
[M2Sr]: https://chart.apis.google.com/chart?cht=tx&chl=M_2=S_0(1%2br)^2%2bS_1(1%2br)%2bS_3
[M3Sr]: https://chart.apis.google.com/chart?cht=tx&chl=M_3=S_0(1%2br)^3%2bS_1(1%2br)^2%2bS_3(1%2br)%2bS_4