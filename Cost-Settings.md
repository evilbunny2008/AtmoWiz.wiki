; Below is an example cost setting for a medium sized split system inverter. You can go<br/>
; [here](https://www.currentforce.com.au/compare-air-conditioners/) or [here](https://airconwa.com.au/air-conditioning-cost-to-run/) to get settings,<br/>
; for or close to your system.<br/>
<br/>
[cost]<br/>
; EER and COP are efficiency values and you may be able to find out the values for your unit at the above websites.<br/>
; For example, a rated cooling capacity of 5.0kW with an EER of 3.3, an aircon will use about 1.5kW of power.<br/>
; Same with COP, a rated heating capacity of 5.5kW with a COP of 3.2, an aircon will use about 1.7kW of power.<br/>
EER=3.3<br/>
COP=3.2<br/>
<br/>
; The rated output capacity of your aircon in kilowatts, it's usually different for heating and cooling.<br/>
; fankw is the average wattage, in kW, to run the fan.<br/>
; offkw is the amount of power consumed, in kW, while off or on standby.<br/>
cool=5.0<br/>
heat=5.5<br/>
fankw=0.050<br/>
offkw=0.012<br/>
<br/>
; Price per kwHr for peak, shoulder and offpeak, set all 3 to the same value if you pay a flat rate for power<br/>
peak=0.50<br/>
shoulder=0.50<br/>
offpeak=0.50<br/>
