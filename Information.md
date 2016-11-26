**Energy Estimation**
These are rt-tick values. 1 second is represented as 8192 ticks on Contiki 2.4. Now you have to get a data sheet and calculate the energy consumption. You have to multiply the time with the operating current and the supply voltage. For RX on the Sky this is roughly 3V and 20mA. With this values you get an energy consumption of 507/8192*3*20 = 3.7 mJ
