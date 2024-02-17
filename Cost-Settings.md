; Below is an example cost setting for a medium sized split system inverter. You can go<br/>
; [here](https://www.currentforce.com.au/compare-air-conditioners/) or [here](https://airconwa.com.au/air-conditioning-cost-to-run/) to get settings,<br/>
; for or close to your system.<br/>
<br/>
[cost]<br/>
; EER and COP are efficiency values and you may be able to find out the values for your unit at the above websites.<br/>
; For example, a rated cooling capacity of 5kW with an EER of 3.0 an aircon will use about 1.6kW of power. Same with COP.<br/>
EER=3.0<br/>
COP=3.0<br/>
<br/>
; The rated output capacity of your aircon in kilowatts, it's usually different for heating and cooling.<br/>
; fankw is the average wattage, in kW, to run the fan.<br/>
; offkw is the amount of power consumed, in kW, while off or on standby.<br/>
cool=5.0<br/>
heat=5.0<br/>
fankw=0.050<br/>
offkw=0.012<br/>
<br/>
; Price per kwHr for peak, shoulder and offpeak, set all 3 to the same value if you pay a flat rate for power<br/>
peak=0.50<br/>
shoulder=0.50<br/>
offpeak=0.50<br/>
