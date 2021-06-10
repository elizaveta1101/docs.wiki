* [Installation](https://github.com/elizaveta1101/docs/wiki/TypeScript#installation)
* [Converting to js](https://github.com/elizaveta1101/docs/wiki/TypeScript#Converting-to-js)
* [How to set type?](https://github.com/elizaveta1101/docs/wiki/TypeScript#How-to-set-type)
* [Types](https://github.com/elizaveta1101/docs/wiki/TypeScript#Types)
* * [boolean](https://github.com/elizaveta1101/docs/wiki/TypeScript#boolean)
* * [number ](https://github.com/elizaveta1101/docs/wiki/TypeScript#number)
* * [string](https://github.com/elizaveta1101/docs/wiki/TypeScript#string)
* * [Types](https://github.com/elizaveta1101/docs/wiki/TypeScript#Types)
* * [Types](https://github.com/elizaveta1101/docs/wiki/TypeScript#Types)
* * [Types](https://github.com/elizaveta1101/docs/wiki/TypeScript#Types)

## Installation

`npm i -g typescript`

## Converting to js
`tsc <filename>`

## How to set type?

`<const, let, var> <variable>: <type> = <value>`

## Types

* ### boolean
* ### number 
   for int, float, bigint
* ### string

* ### Arrays:

   `<type>[]` or `Array<type>`

   example: `number[], string[, Array<string>`

* ### tuple - few types in one array

   `const <varible>: [type1, type2] = [value1, value2]`

   example: 

   `const contact: [string, number] = ['Lisa', 1234]`

* ### any 

   can chagne variable type in different parts of code without errors

   example: 

   `let variable: any = 42;
   variable = 'New string'
   variable = []`

* ### types in functions:

   if nothing returns then type = void

   `function <name>(<value>: <type>, <value>: <type>, ...): <type> {}`


* ### type NEVER

   use NEVER when function returns error and does not complete or when constantly do smth

   examples:

   `function throwError(message: string): never {
      throw new Error(message);
   }
   function infinite(message: string): never {
     while (true) {
     }
   }`

* ### your own types:

   create alias using key word "type"

   example:

   `type Login = string;
   const login: login = 'admin'`

* ### using one of few possible types:

   example:

   `type ID = string | number;
   const id1: ID = 1234;
   const id2: ID = '1234';`

* ### null & undefined

   example: 

   `type SomeType = string | null | undefined;`


