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

<a name="valueClassRef-type-vcref"/>31 Oct 2015 [ericP](../../../ericprud): updated JSON representation: changed value constraint references valueClassRef: foo to be { type: vcref, valueClassRef :foo }
* reason: valueClass, vcand and vcref can be treated uniformly as types, e.g. in vcands.
* [**shexTest diffs**](../commit/d3d5623206afa2225af4fa4ae09c8012dfdd58a7)
* [**shex.js diffs**](../../shex.js/commit/b0d737dbd4121c8b9ce65e1dc1cab68208c3ccf8)

<a name="change-value-to-valueExpr"/>31 Oct 2015 [ericP](../../../ericprud): updated JSON representation: changed tripleConstraint.value to tripleConstraint.valueExpr.
* reason: "value" was misleading and the new grammar will use valueExpr for a disjunction of valueClass, vcref and vcand.
* [**shexTest diffs**](../commit/3ad7e1f6090d2c6dbe6dfc39c31004b3a16334d7)
* [**shex.js diffs**](../../shex.js/commit/c57de18928fdec1902ee41f22385bb3235bc4622)

<a name="judiciously-change-valueClass-to-valueExpr"/>31 Oct 2015 [ericP](../../../ericprud): updated JSON representation: renamed properties:
~ s/schema.valueClasses/schema.valueExprDefns/
~ s/valueClassDefn.value/valueClassDefn.valueExpr/
~ s/valueClassDefn/valueExprDefn/
~ s/valueClassRef/valueExprRef/
* reason: now have a consistent use of "valueExpr".
* [**shexTest diffs**](../commit/35715864d80409b8fb149ba3e4783b732e2413e3)
* [**shex.js diffs**](../../shex.js/commit/bed2fd53261479139d342b2c80a8d25543c271a4)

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

<a name="valueClassRef-type-vcref"/>31 Oct 2015 [ericP](../../../ericprud): updated JSON representation: changed value constraint references valueClassRef: foo to be { type: vcref, valueClassRef :foo }
* reason: valueClass, vcand and vcref can be treated uniformly as types, e.g. in vcands.
* [**shexTest diffs**](../commit/d3d5623206afa2225af4fa4ae09c8012dfdd58a7)
* [**shex.js diffs**](../../shex.js/commit/b0d737dbd4121c8b9ce65e1dc1cab68208c3ccf8)

<a name="change-value-to-valueExpr"/>31 Oct 2015 [ericP](../../../ericprud): updated JSON representation: changed tripleConstraint.value to tripleConstraint.valueExpr.
* reason: "value" was misleading and the new grammar will use valueExpr for a disjunction of valueClass, vcref and vcand.
* [**shexTest diffs**](../commit/3ad7e1f6090d2c6dbe6dfc39c31004b3a16334d7)
* [**shex.js diffs**](../../shex.js/commit/c57de18928fdec1902ee41f22385bb3235bc4622)

<a name="judiciously-change-valueClass-to-valueExpr"/>31 Oct 2015 [ericP](../../../ericprud): updated JSON representation: renamed properties:
~ s/schema.valueClasses/schema.valueExprDefns/
~ s/valueClassDefn.value/valueClassDefn.valueExpr/
~ s/valueClassDefn/valueExprDefn/
~ s/valueClassRef/valueExprRef/
* reason: now have a consistent use of "valueExpr".
* [**shexTest diffs**](../commit/35715864d80409b8fb149ba3e4783b732e2413e3)
* [**shex.js diffs**](../../shex.js/commit/bed2fd53261479139d342b2c80a8d25543c271a4)

<a name="change-vcand-vcor-vcref-to-value"/>20 Oct 2015 [ericP](../../../ericprud): updated JSON representation: renamed properties:
~ s/vcand/valueAnd/
~ s/vcor/valueOr/
~ s/vcref/valueRef/
* [**shexTest diffs**](../commit/84890eca64c411b5eebe2559d8be3c31a04fe645)
* [**shex.js diffs**](../../shex.js/commit/80fb718fb9f4657632d6ef3714101629036c0ddc)

<a name="valueSets-in-square-brackets"/>4 Jan 2016 [ericP](../../../ericprud): updated compact syntax to use []s around valueSets
* [**shexTest diffs**](../commit/e8b42323dab8e551d64ba0d33ba1f7a1a0b969ac)
* [**shex.js diffs**](../../shex.js/commit/b103aebb08df4ff656009f52c4b0b5e47427059a)

