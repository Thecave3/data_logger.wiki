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
acceleration (calibrated)  | Acceleration force along the XYZ local frame (including gravity) |
linear acceleration        | Acceleration force along the XYZ local frame (excluding gravity) |
gravity vector             | Force of gravity along the XYZ local frame |

## Evaluator
Given the different nature of each desired signal, the need for analyzing the same signal under different aspects emerges. Hence the idea of __Evaluator__ object is born.

Each Evaluator is represented by a class that inherits the _SignalEvaluator_ class

```
public abstract class SignalEvaluator {
    abstract double[] predict(double[] sample);
    abstract double getConfidence();
    abstract boolean ready();
}
```
The Detector object will then be able to operate with each Evaluator through these 3 standardized function calls.
Now a basic overlook at the proposed Evaluators is given:

[[/images/signal_evaluator.png]]

Evaluators are partitioned into 2 groups:

Class | Description
------|------------|
  1   | Used to extract Idle, Walking, Falling. Uses a trivial stochastic approach |
  2   | Used to extract ColdStop. Uses proposed approaches [[1]](#1)[[2]](#2)
## References
<a id="1">[1]</a>
G. Costantini, D. Casali, F. Paolizzo, M. Alessandrini, A. Micarelli, A. Viziano, G. Saggio (2018). Towards the enhancement of body standing balance recovery by means of a wireless audio-biofeedback system

<a id="2">[2]</a>
Mancini _et al_.: ISway: a sensitive, valid and reliable measure of postural control. Journal of NeuroEngineering and Rehabilitation 2019 9:59