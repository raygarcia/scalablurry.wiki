<div class="footer">
Created by Raymond Garcia, Ph.D. (ray@fathomdynamics.com) on 10/10/2015.<br>
<p>The MIT License (MIT)<br>
Copyright (c) 2015 Raymond Garcia
</div>

# FCL Conformance

## FCL Basic Level language elements (mandatory)
- [x] Contains input and output variables
- [x] Input variables: maximum of three constant points (degree of membership coordinate = 0 or 1)
- [x] Output variable: constant singletons
- [x] MIN algorithm for AND operator
- [x] MAX algorithm for ACCU
- [x] Defuzzification algorithm: CoGS
- [x] Default value NC, value
- [x] One rule block only
- [x] n subconditions (IF ... IS ...)
- [x] Only one subconclusion

## FCL Extension Level language elements (optional)
- [ ] Containing local variable
- [x] Input & Output variables maximum of four constant or variable points (degree of membership co-ordinate = 0 or 1)
- [x] Conditional aggregation: AND, OR, NOT, *parentheses*
- [x] MIN, PROD activation
- [x] BSUM ACCU methond
- [ ] NSUM ACCU method
- [x] RANGE fuzzification
- [ ] Defuzzification
    - [x] CoG
    - [ ] CoA
    - [ ] LM
    - [ ] RM
- [x] Multiple rule blocks
- [x] n subconditions, n input variables (IF ...)
- [X] n subconclusions, n output variables (THEN ...)
- [X] weighting factor (WITH)
    - [x] Constant value
    - [X] Set using a var

## Open Level language elements
- [x] free input/output membership functions (e.g. Gaussian, exponential)
- [x] more than four membership function points
- [x] degree of membership co-ordinate values from 0 to 1
- [ ] variable membership values