<div class="footer">
Created by Raymond Garcia, Ph.D. (ray@fathomdynamics.com) on 10/10/2015.<br>
<p>The MIT License (MIT)<br>
Copyright (c) 2015 Raymond Garcia
</div>


## Here are some of the features of the configuration file:

| Configuration Key  |        How Scalablurry Uses It (please see the [example](#configExample))       |
| :----------------: | :------------------------------------------------------------------------------ |
| *parser*           | *This is the parent key and every configuration key is nested inside of it.* |
| [fclComment](#fclComment)         | The FCL specification does not specify the the characters for single and multi-line comments.  However, other parts of the entire spec use the sequence " (* " ,  " *) ".  Here, you can specify the single and multi-line comment tokens. |
| [defuzMappings](#defuzMappings)      | The FCL specification mentions 5 Methods: RM, LM, CoG, CoA, and CoGS. <br> It is clearly mixed-case in the specification but other libraries accept all caps.  For instance, JFuzzyLogic uses all caps ("COG" instead of "CoG"). Each defuzzification method is configurable to other spellings |
| [emfMappings](#emfMappings)        | Extended membership function (emf) mappings.  These are primarily used to set up compatibility with other fuzzy logic libraries. The [common emfs](#commonEmfs) are: [Triangular](#Triangular), [Trapetzoidal](#Trapetzoidal), [Gaussian](#Gaussian), [Generalized Bell](#GeneralizedBell), and [Sigmoidal](#Sigmoidal). The common subKeys are token (used by the fcl parser for identity) and limitPrecision (used to determine the range of interest for a function).  |
| [plotPoints](#plotPoints)         | The number of points used when plotting over a range.  Defaults to 100. |
<br><br>
***
## Here is how you use a custom configuration when overridding the built-in configuration:
| Method                                | Syntax                                                                     |
| :------------------------------------ | :------------------------------------------------------------------------- |
| Using Activator                       | activator run -Dconfig.file=<*your config file*>                           |
| Using an exported jar of this project | java -Dconfig.file=<*your config file*> -jar scalablurry-assembly-1.0.jar  |
***
<a name="configExample"></a>
## A configuration file example
``` HOCON
parser {
```
<a name="fclComment"></a>
``` HOCON
  // Comments:
  // The FCL specification does not specify the
  // the characters for single and multi-line comments.
  // However, other parts of the entire spec use the
  // sequence "(*" <comment text> "*)".
  // Here, you can specify the single and multi-line
  // comment tokens
  fclComment{
    singleLine = """//"""
    multiLineBegin = """/*"""
    multiLineEnd = """*/"""
  }
```
<a name="defuzMappings"></a>
``` HOCON
  defuzMappings {
    // The standard uses the following case (mixed case for some):
    // "RM", "LM", CoG", "CoA", "CoGS"
    RM{
      token = RM
    }
    LM{
      token = LM
    }
    COG{
      token = CoG
    }
    COA{
      token = CoA
    }
    COGS{
      token = CoGS
    }
  }
```
<a name="emfMappings"></a>
``` HOCON
  // Extended membership function (emf) mappings
  // Primarily used to set up compatibility with
  // other fuzzy logic libraries
  emfMappings {
```
<a name="defuzMappings"></a>
``` HOCON
    // number of points for membership function estimation
    // like guassian, generized bell, and sigmoidal.
    // The idea is that a table lookup is faster than func calling
    numOfEstimationPoints =25
```
<a name="commonEmfs"></a>
``` HOCON
    # Triangular: triangular min mid max
    # Trapetzoidal: trapetzoidal min midLow midHigh max
    # Gaussian: gaussian mean stdev
    # Generalized bell: generalizedBell a b mean
    # Sigmoidal: sigmoidal gain center
```
<a name="Triangular"></a>
``` HOCON
    Triangular {
      token = triangular
    }
```
<a name="Trapetzoidal"></a>
``` HOCON
    Trapetzoidal {
      token = trapetzoidal
    }
```
<a name="Gaussian"></a>
``` HOCON
    Gaussian {
      token = gaussian  // string used in fcl
      // number of standard deviations from the mean
      // to serve as it's "constant" value end points
      // 3= 99.7%, 5 = 99.9999%
      sdCount = 3
    }
```
<a name="GeneralizedBell"></a>
``` HOCON
    GeneralizedBell {
      token = generalizedBell  // string used in fcl
      // how close should the min get to 0 (tails of the curve)
      // This value must be greater than 0.
      // If not, the range will be -inf to +inf
      limitPrecision = 0.01
    }
```
<a name="Sigmoidal"></a>
``` HOCON
    Sigmoidal {
      token = sigmoidal  // string used in fcl
      // how close should the min get to 0 and the max get to 1
      // must be greater than 0.  If not, the range will be -inf to +inf
      limitPrecision = 0.01
    }

  }
```
<a name="plotPoints"></a>
``` HOCON
  plotting {
    plotPoints = 100 // the number of points used when plotting over a range
  }
}
```
<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>