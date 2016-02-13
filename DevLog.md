<div><b>2016/02/12<b></div>
+ added jLibSvm
+ official Java port for LIB_SVM can't be used for modular projects: just rewrite of C code
+ jLibSvm is a tricky implementation of LIB_SVM 
   + no examples provided (not even unit tests)
   + uses generics but only <tt>SparseVector</tt> parametered kernels are allowed
   + practically, no documentation: e.g., type parameter P and L unexplained (cf P - datapoint, L - label)
   + binary classifier uses L for labels, but internally... 
<TT>L trueLabel = (L)(Object) "true"</tt> 
   + in general, OO concepts are misunderstood worked out clearly
   + it would be a good exercise to take the core Java parts of LIB_SVM and provide a "normal" OO implementation

<div><b>2016/01/12<b></div>
+ added: Praat's .textgrid -> LabelTier -> BinaryTier -> TargetTier
+ rounding to nanosec <br>
<u>problem</u>: zillions of seemingly aligning on intervals (e.g. with 50ms shift) <br>
<u>reason</u>: times in double cause rounding errors: small differences <br>
GUI rounds to milliseconds anyhow: difficult to see the problem <br>
<u>solution</u>: rounding to nanosecond -> small enough to preserve info<br>
+ todo: early byte->double conversion with correct normalization (cf. zero) in order to.. <br>
1) calculate zero crossing <br>
2) plotting to the middle in wave panel <br>


