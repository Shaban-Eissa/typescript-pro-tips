# TypeScript Tips & Tricks - Comprehensive Guide

A well-organized collection of TypeScript tips and tricks for writing cleaner, safer, and more productive code.

## Table of Contents

1. [Basic Configuration & Setup](#1-basic-configuration--setup)
2. [Core Type System](#2-core-type-system)
3. [Literal Types & Constants](#3-literal-types--constants)
4. [Union & Intersection Types](#4-union--intersection-types)
5. [Type Guards & Narrowing](#5-type-guards--narrowing)
6. [Generics](#6-generics)
7. [Utility Types](#7-utility-types)
8. [Advanced Type Patterns](#8-advanced-type-patterns)
9. [Mapped Types](#9-mapped-types)
10. [Conditional Types](#10-conditional-types)
11. [Template Literal Types](#11-template-literal-types)
12. [Branded Types](#12-branded-types)
13. [Best Practices](#13-best-practices)
14. [Modern TypeScript Features](#14-modern-typescript-features)
15. [Performance & Optimization](#15-performance--optimization)


## 1. Basic Configuration & Setup

### 1.1 Enable Strict Mode
**Always enable strict mode for safer code.**
```json
{
  "compilerOptions": {
    "strict": true
  }
}
```
💡 Catches errors early with strict type checks and prevents common pitfalls.

### 1.2 Use Explicit Types Instead of `any`
**Avoid `any` - it removes type safety.**
```typescript
// ❌ Bad
function add(a: any, b: any): any {
  return a + b;
}

// ✅ Good
function add(a: number, b: number): number {
  return a + b;
}
```

### 1.3 Prefer `unknown` over `any`
**Forces type checks before usage.**
```typescript
let value: unknown = "Hello";
if (typeof value === "string") {
  console.log(value.toUpperCase()); // Safe after type check
}
```


## 2. Core Type System

### 2.1 Type Inference
**Let TypeScript infer obvious types, but be explicit when needed.**
```typescript
const name = "Alice"; // inferred as string
const numbers = [1, 2, 3]; // inferred as number[]

// Be explicit for function returns
function greet(name: string): string {
  return `Hi ${name}`;
}
```

### 2.2 Type Assertions (Use with Caution)
**Override TypeScript's inference when you know more than the compiler.**
```typescript
const input = document.getElementById('input') as HTMLInputElement;
```
⚠️ Use carefully since it skips safety checks.

### 2.3 Understanding Type Assignability
**Think of types as sets of possible values.**
```typescript
let str: string = "hi";
let literal: "hi" = "hi";

str = literal;     // ✅ OK - upcasting (specific to general)
literal = str;     // ❌ Error - downcasting (general to specific)
```

### 2.4 Non-Null Assertion Operator (!)
**Use when you're certain a value is not null/undefined.**
```typescript
const name: string | null = "John";
console.log(name!.toUpperCase()); // Trust it's not null
```
⚠️ Risky - runtime errors occur if value is actually null.


## 3. Literal Types & Constants

### 3.1 Literal Types
**Restrict variables to exact values.**
```typescript
type Status = "idle" | "loading" | "success" | "error";
type Review = 1 | 2 | 3 | 4 | 5;
type HttpMethod = "GET" | "POST" | "PUT" | "DELETE";
```

### 3.2 `as const` Assertions
**Lock values and prevent type widening.**
```typescript
const directions = ['North', 'East'] as const;
type Direction = typeof directions[number]; // 'North' | 'East'

const user = { id: 1, name: "John" } as const;
// user.id = 2; ❌ Error - readonly
```

### 3.3 Derive Types from Values
**Eliminate duplication by deriving types from constants.**
```typescript
const currencies = ["EUR", "USD", "GBP"] as const;
type Currency = typeof currencies[number]; // "EUR" | "USD" | "GBP"

const reviewMap = {
  terrible: 1,
  average: 2,
  good: 3,
  great: 4,
  incredible: 5,
} as const;
type Review = typeof reviewMap[keyof typeof reviewMap];
```

## 4. Union & Intersection Types

### 4.1 Union Types (|)
**Allow multiple possible types.**
```typescript
function printId(id: number | string) {
  if (typeof id === "string") {
    console.log(id.toUpperCase());
  }
}

type MediaType = "picture" | "video";
```

### 4.2 Intersection Types (&)
**Combine multiple types into one.**
```typescript
interface Profile { name: string; phone: string; }
interface Auth { email: string; password: string; }
type User = Profile & Auth;

const user: User = {
  name: "John",
  phone: "123",
  email: "a@b.com",
  password: "***"
};
```

### 4.3 Discriminated Unions
**Union types with shared discriminator property.**
```typescript
type Shape = 
  | { kind: 'circle'; radius: number }
  | { kind: 'square'; size: number };

function area(shape: Shape) {
  if (shape.kind === 'circle') {
    return Math.PI * shape.radius ** 2;
  }
  return shape.size ** 2;
}
```

### 4.4 Discriminated Unions for API Responses
**Better than optional fields for type safety.**
```typescript
// ❌ Bad - optional fields can lead to undefined issues
interface APIResponse {
  data?: number;
  error?: string;
}

// ✅ Good - discriminated union
interface Success { success: true; data: number; }
interface Error { success: false; error: string; }
type APIResponse = Success | Error;
```

## 5. Type Guards & Narrowing

### 5.1 Built-in Type Guards
**Use `typeof`, `instanceof`, and `in` for narrowing.**
```typescript
function processValue(value: string | number) {
  if (typeof value === "string") {
    return value.toUpperCase();
  }
  return value.toFixed(2);
}

if ('swim' in animal) {
  animal.swim();
}
```

### 5.2 Custom Type Predicates
**Create your own type guards.**
```typescript
function isString(value: unknown): value is string {
  return typeof value === "string";
}

function isFish(pet: Fish | Bird): pet is Fish {
  return (pet as Fish).swim !== undefined;
}

const x: unknown = "hello";
if (isString(x)) {
  console.log(x.toUpperCase()); // TypeScript knows x is string
}
```

### 5.3 Exhaustiveness Checking with `never`
**Ensure all cases are handled in switch statements.**
```typescript
function assertNever(value: never): never {
  throw new Error(`Unexpected value: ${value}`);
}

switch (shape.kind) {
  case 'circle':
    return Math.PI * shape.radius ** 2;
  case 'square':
    return shape.size ** 2;
  default:
    return assertNever(shape); // Ensures all cases handled
}
```


## 6. Generics

### 6.1 Basic Generics
**Write reusable, type-safe functions.**
```typescript
function identity<T>(value: T): T {
  return value;
}

function wrap<T>(value: T): T[] {
  return [value];
}

function clone<T>(object: T): T {
  return JSON.parse(JSON.stringify(object));
}
```

### 6.2 Generic Constraints
**Limit generics to specific types.**
```typescript
function logLength<T extends { length: number }>(arg: T): T {
  console.log(arg.length);
  return arg;
}

logLength([1, 2, 3]); // ✅ OK
logLength("hello");   // ✅ OK
// logLength(123);    // ❌ Error
```

### 6.3 Multiple Type Parameters
**Use multiple generics for complex operations.**
```typescript
function compose<A, B, C>(f: (x: B) => C, g: (x: A) => B) {
  return (x: A): C => f(g(x));
}

const double = (n: number) => n * 2;
const square = (n: number) => n * n;
const doubleSquare = compose(double, square);
```

### 6.4 Default Generic Parameters
**Provide defaults for optional generic parameters.**
```typescript
type ApiResponse<T = any> = {
  data: T;
  error?: string;
};

const response: ApiResponse<{ id: number }> = {
  data: { id: 1 }
};
```

### 6.5 Variadic Tuple Types
**Work with dynamic tuple lengths.**
```typescript
function join<T extends string[]>(...args: T): string {
  return args.join("-");
}

type Concat<T extends unknown[], U extends unknown[]> = [...T, ...U];
```

### 6.6 When NOT to Use Generics
**Avoid overusing generics.**
```typescript
// ❌ Overkill
function add<T extends number>(a: T, b: T): number {
  return a + b;
}

// ✅ Simple is better
function add(a: number, b: number): number {
  return a + b;
}
```


## 7. Utility Types

### 7.1 Essential Utility Types
**Master the built-in utility types.**
```typescript
interface User {
  id: number;
  name: string;
  email: string;
  age?: number;
}F

type PartialUser = Partial<User>;        // All optional
type RequiredUser = Required<User>;      // All required
type UserEmail = Pick<User, "email">;    // Only email
type UserWithoutAge = Omit<User, "age">; // Everything except age
type ReadonlyUser = Readonly<User>;      // All readonly
```

### 7.2 Advanced Utility Types
**Less common but powerful utilities.**
```typescript
type UserKey = keyof User; // "id" | "name" | "email" | "age"
type NonNullableUser = NonNullable<User['age']>; // number (removes undefined)

// Extract specific types from unions
type Fruit = "apple" | "banana" | "cherry" | "date";
type Tropical = Extract<Fruit, "banana" | "date">; // "banana" | "date"
type NonTropical = Exclude<Fruit, "banana" | "date">; // "apple" | "cherry"
```

### 7.3 Function Utility Types
**Extract types from function signatures.**
```typescript
function connectToDatabase(host: string, port: number) {
  // implementation
}

type DBParams = Parameters<typeof connectToDatabase>; // [string, number]
type DBReturn = ReturnType<typeof connectToDatabase>; // void
```

### 7.4 Record Type
**Create objects with specific key-value patterns.**
```typescript
type UserRole = 'admin' | 'user' | 'guest';
type Permissions = Record<UserRole, string[]>;

const permissions: Permissions = {
  admin: ['read', 'write', 'delete'],
  user: ['read', 'write'],
  guest: ['read']
};
```


## 8. Advanced Type Patterns

### 8.1 Index Signatures
**Define objects with dynamic keys.**
```typescript
enum ParticipationStatus {
  Joined = "JOINED",
  Left = "LEFT",
  Pending = "PENDING",
}

interface Participants {
  [id: string]: ParticipationStatus;
}

type UserProfile = {
  [key: string]: string | number;
};
```

### 8.2 Deep Partial
**Make all properties optional recursively.**
```typescript
type DeepPartial<T> = {
  [K in keyof T]?: T[K] extends object ? DeepPartial<T[K]> : T[K];
};

interface User {
  profile: {
    name: string;
    age: number;
  };
}

const user: DeepPartial<User> = {
  profile: { name: "Ali" } // age is optional
};
```

### 8.3 Object Keys Helper
**Type-safe Object.keys() helper.**
```typescript
function objectKeys<T extends object>(obj: T): (keyof T)[] {
  return Object.keys(obj) as (keyof T)[];
}

const person = { name: "John", age: 30 };
const keys = objectKeys(person); // ("name" | "age")[]
```

### 8.4 Type-Safe Property Access
**Use keyof for safe property access.**
```typescript
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { name: "John", age: 30 };
const name = getProperty(user, "name"); // string
const age = getProperty(user, "age");   // number
```

## 9. Mapped Types

### 9.1 Basic Mapped Types
**Transform existing types programmatically.**
```typescript
type ReadOnly<T> = {
  readonly [K in keyof T]: T[K];
};

type Optional<T> = {
  [K in keyof T]?: T[K];
};
```

### 9.2 Key Remapping with `as`
**Transform property names during mapping.**
```typescript
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type User = { name: string; age: number };
type UserGetters = Getters<User>;
// { getName: () => string; getAge: () => number; }
```

### 9.3 Conditional Property Mapping
**Include/exclude properties based on their types.**
```typescript
type PickByType<T, U> = {
  [P in keyof T as T[P] extends U ? P : never]: T[P];
};

type User = {
  id: number;
  name: string;
  age: number;
  isActive: boolean;
};

type StringProps = PickByType<User, string>; // { name: string }
type NumberProps = PickByType<User, number>; // { id: number; age: number }
```

### 9.4 Object Type Mapping
**Transform object structures.**
```typescript
type PersonKeys = 'name' | 'surname' | 'gender';
type PersonMapObject = { [Key in PersonKeys]: string };

// Transform from existing type
type ObjectPersonMapping = {
  [Key in keyof User]: User[Key];
};
```


## 10. Conditional Types

### 10.1 Basic Conditional Types
**Types that adapt based on conditions.**
```typescript
type IsString<T> = T extends string ? true : false;
type IsArray<T> = T extends any[] ? true : false;

type Test1 = IsString<string>; // true
type Test2 = IsString<number>; // false
```

### 10.2 `infer` Keyword
**Extract types within conditional types.**
```typescript
type UnpackPromise<T> = T extends Promise<infer U> ? U : T;
type UnpackArray<T> = T extends (infer U)[] ? U : T;

type PromiseValue = UnpackPromise<Promise<string>>; // string
type ArrayElement = UnpackArray<number[]>; // number
```

### 10.3 Advanced infer Patterns
**Complex type extraction.**
```typescript
// Extract function parameters
type GetParameters<T> = T extends (...args: infer P) => any ? P : never;

// Extract return type
type GetReturn<T> = T extends (...args: any[]) => infer R ? R : never;

// Extract nested object properties
type DeepValue<T> = T extends { a: { b: infer U } } ? U : never;
type Example = DeepValue<{ a: { b: number } }>; // number
```

### 10.4 Distributive Conditional Types
**Conditional types that distribute over unions.**
```typescript
type ToArray<T> = T extends any ? T[] : never;
type StringOrNumberArray = ToArray<string | number>;
// string[] | number[] (not (string | number)[])
```


## 11. Template Literal Types

### 11.1 Basic Template Literals
**Build string types programmatically.**
```typescript
type Theme = `${"light" | "dark"}-${"red" | "blue"}`;
// "light-red" | "light-blue" | "dark-red" | "dark-blue"

type HTTPMethod = "GET" | "POST" | "PUT" | "DELETE";
```

### 11.2 String Manipulation
**Transform strings at the type level.**
```typescript
type EventName<T extends string> = `${T}Changed`;
type UserEvent = EventName<"user">; // "userChanged"

type Greeting<T extends string> = `Hello, ${T}!`;
type Message = Greeting<"World">; // "Hello, World!"
```

### 11.3 String Pattern Matching with infer
**Extract parts of string patterns.**
```typescript
type GetKeys<T> = T extends `${infer Start}_${string}` ? Start : never;
type Key = GetKeys<"user_id">; // "user"

// Snake case to camel case conversion
type SnakeToCamel<T> = 
  T extends `${infer A}_${infer B}`
    ? `${A}${Capitalize<SnakeToCamel<B>>}`
    : T;

type CamelCase = SnakeToCamel<"user_name_id">; // "userNameId"
```

### 11.4 Deep Object Key Transformation
**Transform nested object keys.**
```typescript
type DeepSnakeToCamel<T> = T extends any[]
  ? { [K in keyof T]: DeepSnakeToCamel<T[K]> }
  : { [K in keyof T as SnakeToCamel<K & string>]: DeepSnakeToCamel<T[K]> };
```


## 12. Branded Types

### 12.1 Basic Branded Types
**Prevent mixing of similar primitive types.**
```typescript
type UserId = string & { readonly _brand: unique symbol };
type Email = string & { readonly _brand: unique symbol };

// These can't be mixed up even though both are strings
function sendEmail(userId: UserId, email: Email) {
  // implementation
}
```

### 12.2 Type Assertion Functions for Brands
**Runtime validation for branded types.**
```typescript
type Email = string & { readonly _brand: unique symbol };

function assertIsEmail(str: string): asserts str is Email {
  if (!str.includes("@")) {
    throw new Error("Invalid email");
  }
}

let email: string = "test@example.com";
assertIsEmail(email);
// Now 'email' is typed as Email
```

### 12.3 Opaque Types
**Enforce domain-specific identity.**
```typescript
type SanitizedString = string & { __brand__: "Sanitized" };

function sanitize(input: string): SanitizedString {
  return input.replace(/[<>]/g, '') as SanitizedString;
}

function renderHTML(safe: SanitizedString) {
  // Can only accept sanitized strings
}
```


## 13. Best Practices

### 13.1 Prefer `interface` over `type` for Objects
**Interfaces are more extendable.**
```typescript
// ✅ Good for objects
interface Person {
  name: string;
  age: number;
}

interface Employee extends Person {
  employeeId: string;
}

// ✅ Good for unions and aliases
type Status = "active" | "inactive";
type ID = string | number;
```

### 13.2 Use Readonly for Immutability
**Prevent accidental modifications.**
```typescript
const numbers: ReadonlyArray<number> = [1, 2, 3];
// numbers.push(4); ❌ Error

type User = {
  readonly id: number;
  name: string;
  age: number;
};
```

### 13.3 Destructuring for Cleaner Code
**Use destructuring for better readability.**
```typescript
function printPerson({ name, age }: { name: string; age: number }) {
  console.log(`${name}, ${age}`);
}

// With interface
interface PersonInfo {
  name: string;
  age: number;
}

function printPersonInfo({ name, age }: PersonInfo) {
  console.log(`${name}, ${age}`);
}
```

### 13.4 Prefer Functional Programming
**Use pure, immutable operations.**
```typescript
const sum = [1, 2, 3].reduce((a, b) => a + b, 0);
const doubled = numbers.map(n => n * 2);
const evens = numbers.filter(n => n % 2 === 0);
```

### 13.5 Use Enums Judiciously
**Consider const enums vs regular enums vs union types.**
```typescript
// Regular enum (generates runtime code)
enum Status { Active, Inactive }

// Const enum (compile-time only, smaller output)
const enum Light { On, Off }

// Union type (often better choice)
type Color = 'red' | 'blue' | 'white';
```

### 13.6 Consistent Naming Conventions
**Follow consistent patterns.**
```typescript
// Good naming
const userProfile: UserProfile = { ... };
interface UserPreferences { ... }
type ApiResponse<T> = { ... };

// Avoid abbreviations
const usr: User = { ... }; // ❌ Bad
const user: User = { ... }; // ✅ Good
```


## 14. Modern TypeScript Features

### 14.1 `satisfies` Operator (TS 4.9+)
**Keep inference while enforcing constraints.**
```typescript
type Role = "admin" | "user";

const config = {
  role: "admin",
  retries: 3,
} satisfies { role: Role; retries: number };

config.role; // inferred as "admin" (not just string)
```

### 14.2 Optional Chaining (?.)
**Safely access nested properties.**
```typescript
const username = user?.profile?.name;
const firstHobby = user?.hobbies?.[0];
```

### 14.3 Nullish Coalescing (??)
**Handle null/undefined cleanly.**
```typescript
// ❌ Wrong with ||
const value = input || "default"; // fails if input is 0 or ""

// ✅ Correct with ??
const value = input ?? "default"; // only null/undefined
```

### 14.4 Template Literal Types (TS 4.1+)
**Advanced string type manipulation.**
```typescript
type Route = `/users/${string}/posts/${string}`;
type ApiEndpoint = `https://api.example.com${Route}`;
```

### 14.5 Recursive Type Aliases (TS 4.1+)
**Model complex nested structures.**
```typescript
type JSONValue = 
  | string 
  | number 
  | boolean 
  | null 
  | JSONValue[] 
  | { [k: string]: JSONValue };
```


## 15. Performance & Optimization

### 15.1 Avoid Deep Nesting
**Flatten conditions for better performance and readability.**
```typescript
// ❌ Bad
if (user) {
  if (user.profile) {
    if (user.profile.settings) {
      // deeply nested
    }
  }
}

// ✅ Good
if (user?.profile?.settings) {
  // clean and performant
}
```

### 15.2 Use Type-Only Imports
**Improve compilation performance.**
```typescript
import type { User } from './types';
import { processUser } from './utils';
```

### 15.3 Modularize Types
**Split types into focused modules.**
```typescript
// types/user.ts
export interface User { ... }

// types/api.ts
export type ApiResponse<T> = { ... }

// types/index.ts
export * from './user';
export * from './api';
```

### 15.4 Use Incremental Compilation
**Configure TypeScript for faster builds.**
```json
{
  "compilerOptions": {
    "incremental": true,
    "tsBuildInfoFile": ".tsbuildinfo"
  }
}
```


## Quick Reference

### Essential Types to Remember:
- `unknown` > `any`
- `readonly` for immutability
- `keyof T` for object keys
- `T[K]` for property access
- `T extends U ? X : Y` for conditions
- `infer` for type extraction
- `as const` for literal types

### Common Patterns:
```typescript
// Type-safe object keys
type Keys<T> = keyof T;

// Optional properties
type Optional<T, K extends keyof T> = Omit<T, K> & Partial<Pick<T, K>>;

// Function that accepts keyof T
function getValue<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
```


This comprehensive guide covers the most important TypeScript patterns and best practices. Master these concepts to write more maintainable, type-safe, and efficient TypeScript code.
