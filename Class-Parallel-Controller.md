


This class implements interface [Controller](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Controller/). 

The class has two private final instance variables:
* **leftController**, which is one of the two controllers running in parallel.
* **rightController**, which is the other controller running in parallel.

Method **next** returns the effect (an [EffectStep](https://github.com/stark-tool/Bio-STARK/wiki/Record-Effect-Step/)) obtained by the parallel application of the effects obtained by applying **next** to **leftController** and to **rightController**. This parallel application of effects is obtained by exploiting method **parallel** of [EffectStep](https://github.com/stark-tool/Bio-STARK/wiki/Record-Effect-Step/).
