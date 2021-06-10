* [Installation](https://github.com/elizaveta1101/docs/wiki/TypeScript#installation)
* [Converting to js](https://github.com/elizaveta1101/docs/wiki/TypeScript#Converting-to-js)
* [How to set type?](https://github.com/elizaveta1101/docs/wiki/TypeScript#How-to-set-type)
* [Types](https://github.com/elizaveta1101/docs/wiki/TypeScript#Types)
  * [boolean](https://github.com/elizaveta1101/docs/wiki/TypeScript#boolean)
  * [number ](https://github.com/elizaveta1101/docs/wiki/TypeScript#number)
  * [string](https://github.com/elizaveta1101/docs/wiki/TypeScript#string)
  * [arrays](https://github.com/elizaveta1101/docs/wiki/TypeScript#Arrays)
    * [tuple](https://github.com/elizaveta1101/docs/wiki/TypeScript#Tuple)
  * [any](https://github.com/elizaveta1101/docs/wiki/TypeScript#Any)
  * [functions](https://github.com/elizaveta1101/docs/wiki/TypeScript#types-in-functions)
  * [never](https://github.com/elizaveta1101/docs/wiki/TypeScript#type-NEVER)
  * [own types](https://github.com/elizaveta1101/docs/wiki/TypeScript#own-types)
  * [several types](https://github.com/elizaveta1101/docs/wiki/TypeScript#several-types)
  * [null & undefined](https://github.com/elizaveta1101/docs/wiki/TypeScript#null--undefined)
* [Interfaces](https://github.com/elizaveta1101/docs/wiki/TypeScript#Interfaces)

## Installation

```
npm i -g typescript
```

## Converting to js
```
tsc <filename>
```

## How to set type?

```
<const, let, var> <variable>: <type> = <value>
```

## Types

* ### Boolean
* ### Number 
   for int, float, bigint
* ### String

* ### Arrays

   ```
   <type>[]` or `Array<type>
   ```

   example: 
   ```
   number[], string[, Array<string>
   ```

  * ### Tuple - several types in one array

   ```
   const <varible>: [type1, type2] = [value1, value2]
   ```

   example: 

   ```
   const contact: [string, number] = ['Lisa', 1234]
   ```

* ### Any 

   can chagne variable type in different parts of code without errors

   example: 

   ```
   let variable: any = 42;
   variable = 'New string'
   variable = []
   ```

* ### types in functions

   if nothing returns then type = void

   ```
   function <name>(<value>: <type>, <value>: <type>, ...): <type> {}
   ```


* ### type NEVER

   use NEVER when function returns error and does not complete or when constantly do smth

   examples:

   ```
   function throwError(message: string): never {
      throw new Error(message);
   }
   function infinite(message: string): never {
     while (true) {
     }
   }
   ```

* ### own types:

   create alias using key word "type"

   example:

   ```
   type Login = string;
   const login: login = 'admin'
   ```

* ### several types

   example:

   ```
   type ID = string | number;
   const id1: ID = 1234;
   const id2: ID = '1234';
   ```

* ### null & undefined

   example: 
   ```
   type SomeType = string | null | undefined;
   ```

## Interfaces
interfaces are like patterns for objects using to set types for all object attributes

* ### interface declaration

   use `readonly` for attribute enabled only for reading

   use `?` for setting not required attribute

   example:

   ```javascript
   interface Rect {
      readonly id: string,
      color?: string,
      size: {
          width: number,
          height: number,
      }
   }

   const rect: Rect = {
      id: '1234',
      color: '#ccc',
      size: {
          width: 20,
          height: 30,
      }
   }
   ```

* ### object declaration of some interface without attributes
   ```
   const rect2 = {} as Rect;
   ```
   or
   ```
   const rect3 = <Rect>{};
   ```

* ### interface inheritance

   ```
   const rect3 = <Rect>{};
   ```