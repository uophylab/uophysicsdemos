---
title: Capacitor Discharge
pira: 1D50.20
category: e-and-m
subcategory: "Electrostatics"
card_picture: IMG_2538.JPG
---

{% picture IMG_2537.JPG %}

### Description ###
A large capacitor connected in series with a light bulb is charged by a DC power supply and then discharged through the load, visibly showing the exponential rise and decay of electric current and stored voltage over time.

### Equipment ###
* Large capacitor
* DC power supply 
* Incandescent lamp
* Single-pole double-throw (SPDT) toggle switch
* Connecting leads with alligator clips

### Instruction ###
* Wire the capacitor in series with the resistor/bulb and connect them to the centre pole of the SPDT switch. Connect one outer throw of the switch to the DC power supply (charging path) and the other outer throw directly back to the opposite terminal of the capacitor (discharging path). Ensure the capacitor's polarity (+ and −) matches the power supply.
* Charging the capacitor: Flip the switch to the power supply position. Observe the bulb flash brightly at first and gradually dim until it goes completely dark.
* Move the switch to the centre open position. Note that the capacitor holds its stored voltage even after being disconnected from the power supply.
* Discharging the capacitor: Flip the switch to the discharge loop. Watch the bulb light up brightly again and slowly fade out as the stored electrical energy drains through the circuit.

### Electroscope ###
{% include youtubePlayer.html id="yLPfeXPmTzE" %}

### Physics ###
When the switch connects the uncharged capacitor to the DC power supply, there is initially zero opposing voltage across the capacitor plates, so a large current surges into the circuit—lighting the bulb brightly. As electrons accumulate on one plate and leave the other, an opposing potential difference ($V_C = Q/C$) builds up across the capacitor, reducing the net driving voltage and causing the charging current to decay exponentially ($I(t) = I_0 e^{-t/RC}$). Once the capacitor voltage equals the supply voltage, current stops flowing and the bulb goes out. Flipping the switch to the discharge path allows the separated charges to flow back through the bulb to neutralize each other. As the stored charge depletes, both the capacitor voltage ($V(t) = V_0 e^{-t/RC}$) and the circuit current drop exponentially back to zero at a rate governed by the RC time constant ($\tau = RC$).

### Concepts ###
* Capacitance ($C = Q/V$): the ability of two separated conductors to store electric charge and electrostatic potential energy ($U = \frac{1}{2}CV^2$).
* RC time constant ($\tau = RC$): the characteristic time required for a capacitor to charge to ~63.2% of its maximum voltage or discharge to ~36.8% of its initial voltage.
* Exponential decay: the rate of charge flow slows down over time because the current depends directly on the remaining voltage difference across the circuit.

### Keywords ###
Capacitor, RC circuit, Charging, Discharging, Capacitance
