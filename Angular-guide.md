# Angular guide

## General
1. Separate components into smart (containing logic) and dumb ones (the ones that only receive data).
2. If you have to duplicate something, try taking it out and reuse. Leave `TODO: DRY` at least.
3. Don't abuse TODO's. Set tasks and bugs.
4. Clean code doesn't require too many comments. But comments are welcome.
5. If you're not sure what code style rule works in your case, look at the existing part and do the same way.

## Templates
1. In templates we use double quotes and spaces instead of tabs
2. Format code with Prettier
3. Don't use `span` with `*ngIf` if you don't need this `span` in DOM. Use `ng-container`.
4. Don't wrap in `ng-container` if you can set a structural directive on an element.
5. Don't use too much nested `ng-container`s.
6. Don't make complex conditions in template inside `*ngIf`. Set a public variable value depending on these conditions.
7. Prefer not to use function calls in a template.
8. When outputing untrusted content, sanitize DOM.
9. When you have too many `ng-template`s, thing about separating your code into components.
10. Don't be obsessed with `div`s. Write semantic HTML.
11. Don't forget attributes. The ones people often forget about: `alt`, `aria`, `target`, `for`, `tabindex`.
12. We separate blocks of code with only one new line break between them.
13. Don't forget to set `:host` styles of the component.

## Logic
1. See TypeScript guide.
2. Don't forget to unsubscribe.
3. Every class method should have only one purpose.
4. Avoid circular dependencies. Keep your code simple.

## External libraries
1. For Angular Material use [official guidelines](https://material.angular.io/guide/theming-your-components) when customizing components 