[mini project 1 c tap FWR.pdf](https://github.com/vipweb09/mini-project/files/11033542/mini.project.1.c.tap.FWR.pdf)


# MINI PROJECT
# RECTIFIER


Rectifiers : it is a digital, logical circuit which is used to convert the ac signal to the pulsating dc signal. It contains p-n junction diode  which conducts the electricity in only forward direction  and at the reversed bias it gets off and we get the pulsating dc signal across the load resistance.
Pulsating -  in the dc output signal 📶 it also contains some components of ac so it is called pulsating signal 
FULL WAVE RECTIFIRE -  It is the circuit which converts the both  (negative and positive } signal into the dc signal so it is called full wave rectifier.
 Center tap full wave rectifier   it contains two identical diodes  which are connected as that at a time only one diode will be In forward bias and another one will be reversed bias  the process of converting ac signal to the dc signal is called rectification.

## OBJECTIVE – The main objective behind this  are 
	To learn circuit design.
	To design a rectifier.
## REQUIREMENTS 

S.no		Name		Range		Quantity	
1	DIODES		2
2	Transformer	220v to 18 volts
Step down	1
3	Resisters	1k- 10k ohm	1
4	CRO		
5	BREAD BORD		1
6	Ac voltage source	220v 50Hz	1
7	Connecting wires		As required

## Principle and WORKING –

It is device which can convert the ac signal to the dc signal.
The ac signal supplied to the rectifier is very high so it can  damage to the circuits, so there is we use the step down transformer so we change the voltage ⚡️220 volts with the 9-18 volts.  
Then we connect the both diodes as shown in figure:-



![Screenshot_2023-03-18-22-40-29-961_com fallenbug circuitsimulator](https://user-images.githubusercontent.com/121581706/226738736-9f75a6af-2b96-4822-9357-0f9bd4ee39a8.png)





In the positive half cycle of the transformed ac  diode 1 will be in the forward bias and diode 2 will be in reversed biased.
And similarly in the negative ❎ half cycle of the transformed ac diode 2 will be in forward bias and the diode 1 will be in the reversed bias .
And a ground supply is connected to the transformer and the load resistance, and diodes are connected with other end of the load resistance.
So that we get a DC voltage signal  as shown in figure.


![Screenshot_2023-03-18-19-09-41-486_com fallenbug circuitsimulator](https://user-images.githubusercontent.com/121581706/226738902-9de7760a-192e-4a02-beba-aed3e9e9dfd2.png)




	The blue 🔵 voltage signal shows to the input voltage 
	The orange 🟠 voltage shows to the DC output voltage 

The out put signal contains the ac component  that is called Ripple.
## RIPPLE FACTOR – it is the factor which shows the ac component in the dc out put. 
To remove the ripple from dc  we use some external elements those are  inductor, capacitor  with various combinations of them.

## Fillers:
## Capacitive filter: 
Here we use capacitor in parallel with the load resistance 
 The capacitor charges when voltage signal is going 0 to peak, and it discharges the energy  when signal is going peak to 0 .
These is how the capacitive filter works with rectifier. 

## Circuit: 
  Due to this charging and discharging of the capacitor  we get the dc out put as shown bellow:







![Screenshot_2023-03-18-19-20-48-842_com fallenbug circuitsimulator](https://user-images.githubusercontent.com/121581706/226739195-3bf38fbe-eee9-46d0-806f-93a6fefea6f6.png)

![Screenshot_2023-03-18-19-11-37-552_com indymobileapp document scanner](https://user-images.githubusercontent.com/121581706/226739201-2aff21a9-574c-46cf-9ade-4cc40f56c29c.png)

![Screenshot_2023-03-18-19-10-42-060_com indymobileapp document scanner](https://user-images.githubusercontent.com/121581706/226739207-20935968-e2c6-4e7d-8289-1db1687eb01f.png)


 Her the red 🔴 signal shows to the capacitive filtered dc output signal it has less ripple.

## Ripple – the value of ac component present in the dc output of the rectifier is called ripple . The smaller value of the ripple factor more effective is the rectifier 
Mathematically it can be expressed as: 

![Screenshot_2023-03-22-02-29-51-495_com microsoft office word](https://user-images.githubusercontent.com/121581706/226739732-8d1cf47c-66ae-49d5-9818-74a39373e12c.png)


The ideal value of the ripple factor  for FWR is 0.482 

## EFFICIENCY:  it is defined  as the dc power delivered to the load to the ac input power from the secondary winding of the transformer.
It is denoted by eta symbol

![Screenshot_2023-03-22-02-30-06-764_com microsoft office word](https://user-images.githubusercontent.com/121581706/226739821-06ef7467-7832-4905-be6f-d6f313f4f09c.png)


Maximum Efficiency= 81.2%

## TUF : It stands for Transformer utilization factor it is defined as the ratio of dc power delivered to the load and the ac rating of the transformer secondary
![Screenshot_2023-03-22-02-30-19-688_com microsoft office word](https://user-images.githubusercontent.com/121581706/226739880-6ca9524a-3227-47ee-8cac-c1ce91be5849.png)


TUF max = 0.812



### AVERAGE –
### DC VOLTAGE = 2Vmax/π 
### DC CURRENT = 2max/π
### RMS CURRENT =Imax/√π
### RMS VOLTAGE = Imax/√π


## APPLICATIONS 



 It is used in most of the digital  and electronics circuit.
Due to the none fluctuating  or stable voltage supply. 
Charger circuit – that is used as power source 



`## Conclusion`
We success fully designed the center taped wave rectifier 
 And calculated the efficiency and the ripple.





Reference :- 
Digital electronics    ( J.B. GUPTA )
Basic electronics       (SANJAY SHARMA )

