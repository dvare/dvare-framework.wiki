## Data Types

The dvare framework has all common data types.  Following is the table giving details about all the data types available in the dvare framework.

| Sr.No | Name            | Description                                       | Literal Syntax            |
| ------|-----------      |---------------------------------------------------|---------------------------|
| 1     |[StringType](https://github.com/dvare/dvare-framework/blob/master/src/main/java/org/dvare/expression/datatype/StringType.java)      | A sequence of Chars.                              | 'dvare framework'         |
| 2     |[IntegerType](https://github.com/dvare/dvare-framework/blob/master/src/main/java/org/dvare/expression/datatype/IntegerType.java)     | 32 bit signed value.                              |  10                       |
| 3     |[FloatType](https://github.com/dvare/dvare-framework/blob/master/src/main/java/org/dvare/expression/datatype/FloatType.java)       | 32 bit IEEE 754 single-precision float.           |  10.10                    |
| 4     |[BooleanType](https://github.com/dvare/dvare-framework/blob/master/src/main/java/org/dvare/expression/datatype/BooleanType.java)      | Either the literal "true" or the literal "false". |  true or false            |
| 5     |[RegexType](https://github.com/dvare/dvare-framework/blob/master/src/main/java/org/dvare/expression/datatype/RegexType.java)        | Java Regular Expressions for String comparison.   |  {regex}                  |
| 6     |[DateType](https://github.com/dvare/dvare-framework/blob/V2.1/src/main/java/org/dvare/expression/datatype/DateType.java)         | Java Time LocalDate.(dd-MM-yyyy) or (yyyy-MM-dd)  | 30-12-2011 or 2011-12-30  |
| 7     |[DateTimeType](https://github.com/dvare/dvare-framework/blob/master/src/main/java/org/dvare/expression/datatype/DateTimeType.java)     | Java Time LocalDateTime. (dd-MM-yyyy-HH:mm:ss)    | 30-12-2011-13:55:40       |
| 8     |[PairType](https://github.com/dvare/dvare-framework/blob/master/src/main/java/org/dvare/expression/datatype/PairType.java)     | org.apache.commons.lang3.tuple.Pair | toPair(KeyLiteral,ValueLiteral)      |
| 9     | [NullType](https://github.com/dvare/dvare-framework/blob/master/src/main/java/org/dvare/expression/datatype/NullType.java)        | Empty Value.                                      | null or NULL              |
| 10     |[StringListType](https://github.com/dvare/dvare-framework/blob/master/src/main/java/org/dvare/expression/datatype/StringListType.java)  | Java List of String values.                       | ['dvare' , 'framework']   |
| 11     |[IntegerListType](https://github.com/dvare/dvare-framework/blob/master/src/main/java/org/dvare/expression/datatype/IntegerListType.java) | Java List of Integer values.                      | [10,  20]                 |
| 12     |[FloatListType](https://github.com/dvare/dvare-framework/blob/master/src/main/java/org/dvare/expression/datatype/FloatListType.java)   | Java List of Float values.                        | [10.10 , 20.00]           |
| 13     |[BooleanListType]() | Java List of Boolean values.                      | [true , false]            |

## Predefined Operations

The dare framework defines a number of operations on the data types. Following is the table giving details of the predefined operations on the data types. 

| Sr.No | Name            | Predefined Operations | Note              |
| ------|-----------      |-----------------------|-------------------|   
| 1     | StringType      | length(), toInteger(), toDate(), append(X), append(X),prepend(X), contains(X), startsWith(X), endsWith(X), substring(Q, P) |  X = String Literal, Q = Integer Literal [start from 1] , P = Integer Literal |
| 2     | IntegerType     | toString()              |                       |
| 3     | FloatType       | toString(), toInteger() |                       |
| 4     | BooleanType     | toString()              |                       |  
| 6     | DateType        | toString(), getYears(), addDays(P), addMonths(P), addYears(P), setDay(P), setMonth(P), setYear(P)|P = Integer Literal |
| 6     | DateTimeType    | toString()              |                       |
| 7     | PairType        | getKey(), getValue()    |                       |