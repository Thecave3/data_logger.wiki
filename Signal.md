To move the user's DFA, a signal must be evaluated from the smartphone accelerometer.


This page contains the list of available SignalEvaluator classes. Each class can output its predicted signal, given the required input.

Signal|
-------|
Idle   |
Moving |
Falling|
ColdStop|

As shown in the previous table, many signals may be extracted from the input set of data. Furthermore, the following set of data will be used in order to infer the best possible signal for the current user action.

Input Data| Description |
----------|-------------|
acceleration (calibrated)  | Acceleration force along with XYZ local frame (including gravity) |
linear acceleration        | Acceleration force along with XYZ local frame (excluding gravity) |
gravity vector             | Force of gravity along with XYZ local frame |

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

In particular, Class 2 Evaluators relies on two acceleration measures, namely:

* Anterior/Posterior acceleration (AP)
* Medial/Lateral Acceleration (ML)

In a controlled environment, it's possible to know a priori the orientation of the accelerometer, however, its not easy to predict how the smartphone will be stored in the patient pockets, hence a new approach should be taken in order to extract the two components. By knowing the gravity vector wrt the local smartphone's frame, and __assuming__ that the patient either stands up or sits, it's possible to extract a plane orthogonal to the gravity vector g, and project the linear accelerations onto it. We think that its possible to assume each point on this plane as a composition of both acc_AP and acc_ML.

The plane can be computed by choosing a new basis such that ``` normalized g ``` is part of it, and the other two vectors form an orthogonal set of axes. __Notice__ that, the given problem has an infinite set of solutions, which means that even by projecting ACC values into the plane, it's not possible to know which axis represents the AP component, and which represents the ML one.

__However__ in the proposed papers [[1]](#1)[[2]](#2) the authors never explicitly differentiate between the two components, for instance in [[1]](#1), after extracting the two components (named x and y), the authors relies on the euclidean distance between the current reading and the baseline reading (It will not be possible to draw asymmetric thresholds to differentiate the regions), while in [[2]](#2) in order to compute the Jerk metric, the sum of square values for both components are used, which again does not strictly require to distinguish the two components.

[[/images/acc_extractor.png]]

## References
<a id="1">[1]</a>
G. Costantini, D. Casali, F. Paolizzo, M. Alessandrini, A. Micarelli, A. Viziano, G. Saggio (2018). Towards the enhancement of body standing balance recovery by means of a wireless audio-biofeedback system

<a id="2">[2]</a>
Mancini _et al_.: ISway: a sensitive, valid and reliable measure of postural control. Journal of NeuroEngineering and Rehabilitation 2019 9:59