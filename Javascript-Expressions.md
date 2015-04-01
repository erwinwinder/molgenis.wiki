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
|Name|Description|
|----|------------|
|[$](#dollar)|Returns the attribute value of the current entity.|
|[[value]]|Returns the javascript value of the expression.|
|[[pow]]|Returns the value raised to the power of the operand.|
|[[div]]|Returns result of first operand value divided by second operand value.|
|[[age]]|Returns the age if the value is a date|
|[[map]]|Uses a lookup table to map ta value to another|
|[[eq]]|Returns if left operand value is equal to right operand value.|
|[[isNull]]|Returns true if the value is `null`.|
|[[not]]|Returns the logically not of the left operand value.|
|[[or]]|Returns the logically or of the left operand value and the right operand value.|
|[[gt]]|Returns if left operand value is greater than right operand value.|
|[[lt]]|Returns if left operand value is lower than right operand value.|
|[[ge]]|Returns if left operand value is greater equal than right operand value.|
|[[le]]|Returns if left operand value is lower equal than right operand value.|

### <a name="dollar"></a> $
---
Returns the attribute value of the current entity.
  
**Syntax**  
`$(attributeName)`
  
**Parameters**  
_attributeName_, the name of the attribute where to retrieve the value for.
  
**Example**  
`$('myattribute')`