In PolyEngine we wanted to establish a modern coding style that is clean, easily readable, maintable, explicit and compliant with gaming industry conventions. Suggestions for changes are welcome.

**WARNING! This guidelines are work in progress.**

## 1. General naming scheme
1. All class names should be written in PascalCase, e.g. `TransformComponent`, `GLRenderingDevice`.
2. All class fields should be written in PascalCase as well, e.g. `MovementSpeed`, `ObjectID`.
3. All local variables and constants should be written in camelCase, e.g. `lastMovementSpeed`, `tmpCache`.
4. All global (or static, with exception to static method fields) constants should be written in all capital letters with underscores separating each word, e.g. `MEMORY_ALIGNMENT`, `MAX_COUNT`.
5. All global variables should be written in PascalCase with "g" prefix, e.g. `gEngine`, `gLogger`.
6. All defines should be written in all capital letters with underscores separating each word, e.g. `RTTI_PROPERTY(...)`, `MAX_FLOAT`.
7. When defining aliases `using` should be preferred to `typedef`, especially for function pointers.
8. Use tabs to indent code instead of spaces.
9. All engine code, if possible, should be placed under namespace `Poly`.

## 2. Code layout
1. All brackets should be placed in new line of code. Exceptions are: 
* Very short or empty method/functions/lambdas definitions, in such case these definitions should be placed in one line.
* Constructor calls using brackets.

For example:
```
if(shouldUpdate)
{
    Update();
    shouldUpdate = false;
}
else
    shouldUpdate = true;
```
2. Omitting brackets in if/while/for is allowed when there is only one line of code.
