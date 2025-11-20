# Asynchronous-SAR-ADC-with-a-C2C-Bank

Inspired by @muhammadaldacher from his https://github.com/muhammadaldacher/Analog-Design-of-Asynchronous-SAR-ADC. 

Building a SAR ADC with a C2C Ladder Bank instead of a binary weighted array.

Advantages:
  --> Space saving, metal caps that are used for these banks are usually large in size (compared to MOS caps)
  --> Reduced input capacitance into the comparator (which is highly susceptible) and output capacitance into the bootstrapped switch
Disadvantages:
  --> Nonmonotonic output voltage of the ladder --> Needs some trimming
  --> Require more switches to reset additional nodes from the ladder (introducing more linearity problem)
