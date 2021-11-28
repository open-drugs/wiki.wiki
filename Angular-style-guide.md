# Angular style guide

## Templates
1. Use double quotes
2. Format code with Prettier
3. Don't use `span` with `*ngIf` if you don't need this `span` in DOM. Use `ng-container`.
4. Don't wrap in `ng-container` if you can set a structural directive on an element.
5. Don't use too much nested `ng-container`s.
6. Don't make complex conditions in template inside `*ngIf`. Set a public variable value depending on these conditions.
7. Prefer not to use function calls in a template.
8. When outputing untrusted content, sanitize DOM.