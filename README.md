# Adaptive PID control for AC voltage regulation

**IEEE ICEPG 2025 · Power electronics · MATLAB and Simulink**

How quickly can an AC regulator settle when the input voltage and frequency change? Our simulated controller settled in **5.021–5.076 ms** across the four input conditions reported in Table 1 of our paper.

![Input voltage, settling time and output frequency across four simulated conditions](figures/regulation.svg)

[Publication record](https://jglobal.jst.go.jp/en/detail?JGLOBAL_ID=202602214419471186) · [Table 1 data](data/operating-points.csv) · [Controller design](#how-the-controller-works)

## How the controller works

The controller uses a three-layer neural network to adjust the proportional, integral and derivative gains of a discrete PID loop. The model samples the reference voltage, measured output and tracking error every millisecond.

![Signal flow from voltage reference through the neural network and PID to the inverter, with output feedback](figures/control-loop.svg)

- **Gain tuning.** Three inputs feed five hidden neurons. The three outputs set the PID gains.
- **Power conversion.** The PID output controls the PWM duty cycle. A rectifier, inverter and RLC filter form the AC–DC–AC power stage.
- **Feedback.** The model compares the filtered output with the reference and updates the next control step.

## Reading the results

At 220 V and 50 Hz input, the simulated output settled in 5.021 ms. Across all four tabulated cases, the mean was 5.0615 ms and the largest absolute deviation from the 50 Hz target was 0.414 Hz. The phase-locked loop plays the main role in determining frequency.

These values come from an idealized simulation. The repository contains the design overview and results. The Simulink model and firmware are outside the scope of this release.

## Publication

Zhitong Li, Yida Zhang, **Yuyao Deng** and Xin Li. [Design of a Voltage Stabilized Power Supply Based on Back-Propagation Neural Network PID Control](https://jglobal.jst.go.jp/en/detail?JGLOBAL_ID=202602214419471186). *2025 IEEE 7th International Conference on Energy, Power and Grid (ICEPG)*, pp. 735–740.

The linked record lists the paper and authors. Table 1 is the source for the values above.

[More embedded systems projects by Yuyao Deng](https://github.com/lzrnr)
