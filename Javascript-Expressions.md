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
|[value](#value)|Returns the javascript value of the expression.|
|[pow](#pow)|Returns the value raised to the power of the operand.|
|[div](#div)|Returns result of first operand value divided by second operand value.|
|[age](#age)|Returns the age if the value is a date|
|[map](#map)|Uses a lookup table to map ta value to another|
|[eq](#eq)|Returns if left operand value is equal to right operand value.|
|[isNull](#isNull)|Returns true if the value is `null`.|
|[not](#not)|Returns the logically not of the left operand value.|
|[or](#or)|Returns the logically or of the left operand value and the right operand value.|
|[gt](#gt)|Returns if left operand value is greater than right operand value.|
|[lt](#lt)|Returns if left operand value is lower than right operand value.|
|[ge](#ge)|Returns if left operand value is greater equal than right operand value.|
|[le](#le)|Returns if left operand value is lower equal than right operand value.|

# <a name="dollar"></a> $
Returns the attribute value of the current entity.
  
**Syntax**  
`$(attributeName)`
  
**Parameters**  
_attributeName_, the name of the attribute where to retrieve the value for.
  
**Example**  
`$('myAttribute')`
  
# <a name="value"></a>value
Returns the javascript value from the expression.  

**Syntax**  
`value()`  

**Parameters**  
None  

**Example**  
`$('myAttribute').value()`

# <a name="pow"></a>pow
Returns the value raised to the power of the argument. 

**Syntax**  
`pow(power)`  

**Parameters**  
_power_, the power to raise the value to.  

**Example**  
`$('myAttribute').pow(2)`

# <a name="div"></a>div
Returns result of first operand value divided by second operand value. The operands must be either be of integer or decimal type. The result of the div operations is always of decimal type.

**Syntax**  
`div(value)`  

**Parameters**  
_value_, he right operand Value.  

**Example**  
`$('myAttribute').div($('anotherAttribute'))`

# <a name="age"></a>age
Returns the age in years if the value is a date.

**Syntax**  
`age()`  

**Parameters**  
None

**Example**  
`$('myDateAttribute').age()`

# <a name="map"></a>map
Returns the age in years if the value is a date.

**Syntax**  
`age()`  

**Parameters**  
None

**Example**  
`$('myDateAttribute').age()`
