---

# StatisticalUtils

## Overview

The `StatisticalUtils` class in the `software.bluelib.utils.math` package provides methods for performing various statistical calculations on arrays of double values. This utility class enables the calculation of key statistical metrics, including mean, median, mode, standard deviation, variance, range, and the coefficient of variation.

### Key Methods

1. **calculateMean(double[])**  
   Computes the mean (average) of an array of values.
   ```java
   double mean = StatisticalUtils.calculateMean(new double[]{1.0, 2.0, 3.0, 4.0});
   ```

2. **calculateMedian(double[])**  
   Finds the median of an array of values.
   ```java
   double median = StatisticalUtils.calculateMedian(new double[]{1.0, 2.0, 3.0});
   ```

3. **calculateMode(double[])**  
   Determines the mode (most frequent value) in an array of values.
   ```java
   double mode = StatisticalUtils.calculateMode(new double[]{1.0, 2.0, 2.0, 3.0});
   ```

4. **calculateStandardDeviation(double[])**  
   Calculates the standard deviation of an array of values.
   ```java
   double stdDev = StatisticalUtils.calculateStandardDeviation(new double[]{1.0, 2.0, 3.0, 4.0});
   ```

5. **calculateVariance(double[])**  
   Computes the variance of an array of values.
   ```java
   double variance = StatisticalUtils.calculateVariance(new double[]{1.0, 2.0, 3.0, 4.0});
   ```

6. **calculateRange(double[])**  
   Determines the range (difference between the maximum and minimum) of an array of values.
   ```java
   double range = StatisticalUtils.calculateRange(new double[]{1.0, 3.0, 7.0, 2.0});
   ```

7. **calculateCoefficientOfVariation(double[])**  
   Calculates the coefficient of variation (CV) of an array of values.
   ```java
   double cv = StatisticalUtils.calculateCoefficientOfVariation(new double[]{10.0, 12.0, 15.0});
   ```

### Usage Notes

- **Error Handling:** If an input is invalid (e.g. empty array), the method throws an appropriate exception and logs an error message.
- **Utility Design:** This class cannot be instantiated, as it includes a private constructor and only static methods.

By using `StatisticalUtils`, you can streamline statistical calculations and improve the reliability of your statistical analysis across your mod or application.

---