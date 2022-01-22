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
[M1]: https://chart.apis.google.com/chart?cht=tx&chl=M_1
[M1]: https://chart.apis.google.com/chart?cht=tx&chl=M_1
[M2]: https://chart.apis.google.com/chart?cht=tx&chl=M_2
[M0Sr]: https://chart.apis.google.com/chart?cht=tx&chl=M_0=S_0
[M1Sr]: https://chart.apis.google.com/chart?cht=tx&chl=M_1=S_0(1%2br)%2bS_1
[M2Sr]: https://chart.apis.google.com/chart?cht=tx&chl=M_2=S_0(1%2br)^2%2bS_1(1%2br)%2bS_3
[M3Sr]: https://chart.apis.google.com/chart?cht=tx&chl=M_3=S_0(1%2br)^3%2bS_1(1%2br)^2%2bS_3(1%2br)%2bS_4