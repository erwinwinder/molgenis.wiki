## Introduction
Javascript expressions can be used to define mappings between datasets in the molgenis datamapper and for the 'expression' and 'validationExpression' columns of the EMX 'attributes' sheet.

## Syntax
The javascript API offers a simple way to access attribute values of an entity.

### Selector
The '$' function returns the attribute value of the current entity. Each script is run within it's own entity context.

### Chaining
Methods from this API return an object to which a method can be directly applied. This allow method calls chaining.

### Examples
    $('gender').isNull().not().value()
    $('gender').eq('Female').or($('name').isNull()).value()

## Methods
