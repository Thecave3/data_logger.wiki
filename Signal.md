To move the user's DFA, a signal must be evaluated from the smartphone accelerometer.


This page contains the list of available SignalEvaluator classes. Each class is able to output its predicted signal, given the required input.

Signal|
-------|
Idle   |
Moving |
Falling|
WarmStop|
ColdStop|

As shown in the previous table, many signals may be extracted from the input set of data. Furthermore, the following set of data will be used in order to infer the best possible signal for the current user action.

Input Data| Description |
----------|-------------|
acceleration (calibrated)  | Acceleration force along the xyz local frame (including gravity) |
linear acceleration        | Acceleration force along the xyz local frame (excluding gravity) |
gravity vector             | Force of gravity along the xyz local frame |



## References
<a id="1">[1]</a>
G. Costantini, D. Casali, F. Paolizzo, M. Alessandrini, A. Micarelli, A. Viziano, G. Saggio (2018). Towards the enhancement of body standing balance recovery by means of a wireless audio-biofeedback system