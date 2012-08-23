# Singular Value Decomposition

## Introduction 

The S-Space package provides wrappers around several singular value decomposition implementations.  We currently have support for the following systems, in order of preference:

 * [SVDLIBC] (http://tedlab.mit.edu/~dr/SVDLIBC/) or try the version [here] (https://github.com/lucasmaystre/svdlibc)
 * [Matlab] (http://www.mathworks.com/products/matlab)
 * [GNU Octave] (http://www.gnu.org/software/octave/).  Note that the required sparse svd method is in an optional package and requires that the [ARPACK bindings for Octave] (http://octave.sourceforge.net/arpack/index.html)  are installed.
 * [JAMA] (http://math.nist.gov/javanumerics/jama/).  Note that should JAMA be used, it needs to be specified in the `CLASSPATH` variable.  In addition, if used from within a `.jar`, the `jama.path` property must be set to the jar file.
 * [COLT] (http://acs.lbl.gov/~hoschek/colt/)   Note that should COLT be used, it needs to be specified in the `CLASSPATH` variable.  In addition, if used from within a `.jar`, the `colt.path` property must be set to the jar file.


All S-Space implementations are permitted to use any of the tools above.  However, note that each has its own scalability limitations.  We recommend SVDLIBC as it is the most scalable option.  Additionally, any user of S-Space releases are only required to have at least one of the implementations installed.

### Notes about the implementations ###
 * We also currently bundle `SVDLIBJ`, a Java port of `SVDLIBC`, but it has unpredictable behavior depending the the number of requested dimensions, so we recommend against using it.
 * If JAMA or COLT are to be used, they need to be specified in the `CLASSPATH` variable.  If you wish to use these methods in a S-Space model by invoking a jar, you will need to specify the system property `jama.path` or `colt.path` to point to the appropriate jar.  To set this on the command-line, use `-Djama.path=<.jar location>`.
 * The S-Space implementation will work with any of these implementations.  However, note that each has its own scalability limitations.  We recommend SVDLIBC as it is the most scalable option.  However, our performance tests have shown that SVDLIBJ performs around ~92% as fast as SVDLIBC (when compiled with icc on a core2 processor), which is fairly competitive (although it gives incorrect results for some dimensions).

## Using SVD in an S-Space

S-Space implementations can use the SVD through the [`SingularValueDecomposition`] (http://fozziethebeat.github.com/S-Space/apidocs/edu/ucla/sspace/matrix/factorization/SingularValueDecomposition.html) interface.  Simply choose an [implementation](http://fozziethebeat.github.com/S-Space/apidocs/edu/ucla/sspace/matrix/factorization/package-frame.html) that you have installed, or even easier, call `SVD.getFastestAvailableFactorization()`, which will return the fastest available implemenation.