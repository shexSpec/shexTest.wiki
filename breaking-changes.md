27 Aug 2015 [ericP](../../../ericprud): updated JSON representation: unbounded repetition was recorded as undefined max; now max = "*".
* reason: Old behavior was inconsistent because if min and max were undefined, card was assumed to be {1,1}.
* shexTest diffs: https://github.com/shexSpec/shexTest/commit/6c09753138d94730d6ae93502f7099185d4680f2
* shex.js diffs: https://github.com/shexSpec/shex.js/commit/e4105e914381bbc8ddf5d55ebcef12033fc002f6