<a name="unbounded-max-cardinality"/>27 Aug 2015 [ericP](../../../ericprud): updated JSON representation: unbounded repetition was recorded as undefined max; now max = "*".
* reason: Old behavior was inconsistent because if min and max were undefined, card was assumed to be {1,1}.
* [**shexTest diffs**](../commit/6c09753138d94730d6ae93502f7099185d4680f2)
* [**shex.js diffs**](../../shex.js/commit/e4105e914381bbc8ddf5d55ebcef12033fc002f6)

<a name="add-properties-to-nested-expr"/>29 Aug 2015 [ericP](../../../ericprud): the [["(" someOfShape ")" cardinality? annotation* semanticActions]] [production](http://www.w3.org/2005/01/yacker/uploads/ShEx3?lang=perl&markup=html#prod-ShEx3-unaryShape) attaches properties (cardinality, annotations, semantic actions) to the nested shape unless they collide with inner properties. If so, they are added to an excapsulating `wrapper` object. This places attributes on the nested object, e.g. a `someOf`. The old representation included lots of [arcane heuristics](https://github.com/shexSpec/shex.js/blob/e4105e914381bbc8ddf5d55ebcef12033fc002f6/lib/ShExJison.jison#L596).
* reason: eliminate spurious `group` objects with a single expression.
* [**shexTest diffs**](../commit/dca9e0b0d631565b1b7b5d4063e9660a6655bf35)
* [**shex.js diffs**](../../shex.js/commit/e0b4f289f7bd637ebf47a0e20a28dec673ec763f)

<a name="remove-mf-from-mf-entries"/>20 Sept 2015 [hsolbrig](../../../hsolbrig): the "mf:entries" label in the manifest.jsonld and accompanying manifest-context.jsonld was confusing, as it implied a namespace where none existed.  Changed `"mf:entries": {"@id": "mf:entries"...` to `"entries" : {"@id": "mf:entries" ...` in the context and changed `"mf:entries" : [...` to just `"entries" : [...` in the manifest itself.
* [**shexTest diffs**](../commit/f0a28a7c13ae22e132f9dfe3db3fa80791cc15cb)
* [**test-suite diffs**](../../test-suite/commit/4299ad2306e39cfcbd62cc323b93a67e562fe7ba)
