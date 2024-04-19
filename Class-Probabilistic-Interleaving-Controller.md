This class implements interface [Controller](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Controller/).
The class has three private final instance variables:
* **p**, which is a probability weight.
* **leftController**, which is one of the two controllers running in interleaving.
* **rightController**, which is the other controller running in interleaving.

Method **next** generates a random number.
If this number is less than **p**, then **leftController** moves, otherwise **rightController** moves.
In the former case, the method obtains an effect (i.e. an [EffectStep](https://github.com/stark-tool/Bio-STARK/wiki/Record-Effect-Step)) by calling the method **next** of **leftController** and returns it after having composed its new controller in probabilistic interleaving with **rightController**.
In the latter case, the method obtains an effect by calling the method **next** of **rightController** and returns it after having composed its new controller in probabilistic interleaving with **leftController**.
