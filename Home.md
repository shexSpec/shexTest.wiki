**shexTest** - Shape Expressions test repository

Organization:
* [**schemas**](../tree/master/schemas/) - Shape Expressions compact syntax (ShExC) schemas. These provide the compact syntax representation of the JSON structures in [parsedSchemas](../tree/master/parsedSchemas/). On their own, these can be treated as positive syntax tests.
* [**negativeSyntax**](../tree/master/negativeSyntax/) - Negative syntax tests for Shape Expressions compact syntax. A ShExC parser should fail all of these tests.
* [**illDefined**](../tree/master/illDefined/) - Negative semantics tests written in ShExC. A parser may accept these ShExC strings, but a validator should reject them as being outside the expressivity of ShEx.
* [**parsedSchemas**](../tree/master/parsedSchemas/) - JSON representations of the [ShExC schemas](../tree/master/schemas/).
* [**ASTs**](../tree/master/ASTs/) - JSON representation of traditional atomata representations of the [ShExC schemas](../tree/master/schemas/).
* [**validations**](../tree/master/validations/) - JSON representations of the results of validating [ShExC schemas](../tree/master/schemas/) against instance data. The [JSON validations](../tree/master/validations/manifest.json) associates a schema and some input data with a validation result.