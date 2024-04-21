This class implementing [DistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-DistanceExpression/) model distance expressions that evaluates a distance expression in all instants in a time points interval and return the minimum over the obtained values.

The class has three private final variables:
* **from**, which is the left bound of the time points interval.
* **to**, which is the right bound of the time points interval.
* **expression**, which is the distance expression that will be evaluated in all times in the interval.

Method **compute** calls **compute** on distance expression **expression** for all times in the interval and returns the minimum of the obtained values.

Method **evalCI** calls **evalCI** on distance expression **expression** for all times in the interval and returns the minimum of the obtained values, component by component.
          