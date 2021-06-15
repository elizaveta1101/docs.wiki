* [Installation](https://github.com/elizaveta1101/docs/wiki/TypeScript#installation)
* [Converting to js](https://github.com/elizaveta1101/docs/wiki/TypeScript#Converting-to-js)
* [How to set type?](https://github.com/elizaveta1101/docs/wiki/TypeScript#How-to-set-type)
* [Types](https://github.com/elizaveta1101/docs/wiki/TypeScript#Types)
* [Interfaces](https://github.com/elizaveta1101/docs/wiki/TypeScript#Interfaces)
* [Enum](https://github.com/elizaveta1101/docs/wiki/TypeScript#Enum)
* [Functions](https://github.com/elizaveta1101/docs/wiki/TypeScript#Functions)
* [Classes](https://github.com/elizaveta1101/docs/wiki/TypeScript#Classes)
* [Guards](https://github.com/elizaveta1101/docs/wiki/TypeScript#Guards)
* [Generic](https://github.com/elizaveta1101/docs/wiki/TypeScript#Generic)
* [Operators](https://github.com/elizaveta1101/docs/wiki/TypeScript#Operators)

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
  naming: `I<Name>`. For example, `IClock`

  use `readonly` for attribute enabled only for reading

  use `?` for setting not required attribute

  example:

   ```typescript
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

* ### object declaration
   ```
   const rect2 = {} as Rect;
   ```
  or
   ```
   const rect3 = <Rect>{};
   ```

* ### interface inheritance

   ```typescript
   interface RectWithArea extends Rect {
        getArea: () => number
   } 
   ```

  example:

    ```typescript
    const rect4: RectWithArea = {
        id: '1234',
        size: {
          width: 20,
          height: 20,
        },
        getArea(): number {
            return this.size.width * this.size.height;
        } 
    } 
    ```

* ### interfaces & classes
    ```typescript
    interface IClock {
        time: Date
        setTime(date: Date): void
    }
  
    class Clock implements IClock {
        time: Date = new Date()
        
        setTime(date: Date): void {
        this.time = date
        }
    }
    ```

* ### types for dynamic keys in obj

    ```typescript
    interface Styles {
        [key: string]: string
    }
    
    const css: Styles = {
        border: '1px solid black',
        margin: '1px',
        borderRadius: '5px'
    }
    ```

## Enum
Structure:

```typescript
enum Membership{
    Simple,
    Standard,
    Premium
}

const membership = Membership.Standard; //1 (index of 'standard in enum')
const membreshipReverse = Membership[2]; //premium 

enum SocialMedia {
    VK = 'VK',
    FACEBOOK = 'FACEBOOK',
    INSTAGRAM = 'INSTAGRAM'
}

const social = SocialMedia.INSTAGRAM; //INSTAGRAM (returns value)
```

## Functions
examples:
```typescript
function add(a: number, b: number): number {
    return a+b
}
function toUpperCase(str: string): string {
    return str.trim().toUpperCase()
}
```

* ### overload
  define all possible function calls ant their results type

  example

    ```typescript
    interface MyPosition {
        x: number | undefined,
            y: number | undefined,
    }
    
    interface MyPositionWithDefault extends MyPosition {
    default: string
    }
    
    function position(): MyPosition;
    function position(a: number): MyPositionWithDefault;
    function position(a: number, b:number): MyPosition;
    
    function position(a?: number, b?:number) {
        if (!a && !b) {
            return {x: undefined, y: undefined}
        }
        if (a && !b) {
            return {x: a, y: undefined, default: a.toString()}
        }
        return {x: a, y: b}
    }
    ```

## Classes
* ### Differ from ES6 classes
modificator `readonly`

example:

```typescript
class Car {
  readonly model: string
  readonly numberOfWheels: number = 4

  constructor(theModel: string) {
    this.model = theModel;
  }
}

//Better code
class Car {
  readonly numberOfWheels: number = 4;
  constructor(readonly model: string) {}
}
```

* ### Attribute types
  * **_protected_** is available from original and inherited classes
  * **_private_** is available only for original class
  * **_public_** is available for all instances

example:

```typescript
class Animal {
    protected voice: string = '';
    public color: string = 'black';
    
    constructor() {
        this.go();
    }
    
    private go() {
        console.log('go');
    }
}

class Cat extends Animal {
    public SetVoice(voice: string): void {
        this.voice = voice;
    }
    //cannot use go() here
}

const cat = new Cat();
cat.SetVoice('test');
//cannot use go() here
//cannot use voice here
```

* ###Abstract class
abstract classes doesn't compile

example:

```typescript
abstract class Component {
    abstract render(): void
    abstract info(): string
}

class AppComponent extends Component {
    render() {
        console.log('the component is rendering')
    }
    info(): string {
      return 'some info';
    }
}
```

## Guards `typeof` & `instanceof`
Guards are additional constructions helping to work with types

examples:

```typescript
//======== typeof can define type of variable
function strip(x: string | number) {
    if (typeof x === 'number') {
        return x.toFixed(2)
    }
    return x.trim()
}

//========= instanceof can define the original class
class MyResponse {
    header = 'response header'
    result = 'response result'
}
class MyError {
    header = 'error header'
    message = 'error message'
}

function handleO(res: MyError | MyResponse) {
    if (res instanceof MyResponse) {
        return {
            info: res.header + res.result
        }
    }
    return {
        info: res.header + res.message
    } 
    
}

//=======

type AlertType = 'success' | 'danger' | 'warning'

function setAlertType(type: AlertType) {
    //....
}

setAlertType('danger');
setAlertType('warning');
// setAlertType('default'); is not allowed
```

## Generic
When we set type, firstly we should say what object is and then set it's type

example:

```typescript
const arrayOfNumbers: Array<number> = [1,1,2,3,5];

//function that get values of different type
function reverse<T>(array: T[]): T[] {
    return array.reverse()
}
```

## Operators
* ### `keyof`
  select all keys from type object
  ```
  interface <typeObj> {
    <key>: type
  }
  type <name> = keyof <typObj>
  ```
* ### `Exclude`
  select all keys from current type object without mentioned keys
  ```
  type <name> = Exclude<keyof <typeObj>, <excluded key 1> | <excluded key 2> | ...>
  ```
* ### `Pick`
  select all mentioned keys from current type object
  ```
  type <name> = Pick< <typeObj>, <picked key 1> | <picked key 2> | ...>
  ```
example:

```typescript
interface Person {
  name: string
  age: number
}

type PersonKeys = keyof Person // 'name' | 'age'

let key: PersonKeys = 'name';
key = 'age'
// key = 'job' is not allowed

type User = {
  _id: number
  name: string
  email: string
  createdAt: Date
}

type UserKeysNoMeta1 = Exclude<keyof User, '_id' | 'createdAt'> // 'name' | 'email'
type UserKeysNoMeta2 = Pick<User, 'name' | 'email'> // 'name' | 'email'
```