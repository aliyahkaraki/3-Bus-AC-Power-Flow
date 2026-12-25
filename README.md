# Three-bus AC power flow with distributed solar

I built this Python model to explore how a change at one bus affects voltage and power losses across a network. I compared three scenarios by varying demand and solar generation at Bus 3.

**Adding 20 MW of local solar reduced simulated network losses by about 25%**, from 2.24 MW to 1.67 MW. Bus 3 voltage rose from 0.9738 to 0.9821 pu.

[View the calculations and both plots in the notebook](3_Bus_AC_Power_Flow_Analysis_Using_Newton_Raphson.ipynb)

## Results

| Scenario | Bus 3 demand (MW) | Local solar (MW) | Bus 3 voltage (pu) | Network losses (MW) |
| --- | ---: | ---: | ---: | ---: |
| Base case | 60 | 0 | 0.9738 | 2.24 |
| Higher demand | 75 | 0 | 0.9672 | 2.91 |
| Local solar | 60 | 20 | 0.9821 | 1.67 |

| Bus 3 voltage | Real power losses |
| :---: | :---: |
| ![Bus 3 voltage by scenario](voltage.png) | ![Network losses by scenario](losses.png) |

With solar supplying 20 MW locally, Bus 3 draws 40 MW of real power from the network. Less current flows through the lines feeding Bus 3, reducing their resistive losses.

## How the model works

I used NumPy to build the bus admittance matrix and solve the AC power flow equations with the Newton–Raphson method. Each iteration updates the voltage angles at buses 2 and 3 and the voltage magnitude at Bus 3. I then calculated line flows and losses and plotted the results with Matplotlib.

## Assumptions and limitations

The model uses a 100 MVA base. Bus 1 balances the network, Bus 2 supplies 50 MW at 1.01 pu, and Bus 3 draws 25 MVAr in all three cases. Solar supplies real power only. These are steady-state snapshots, so the 25% reduction applies to this operating point and does not predict annual energy or bill savings.
