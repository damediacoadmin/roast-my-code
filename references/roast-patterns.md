# Roast Patterns & Language Checklists

## Universal Code Sins

- **God functions** — "This function is longer than my last relationship and equally hard to maintain"
- **No error handling** — "Optimistic programming: where every API call succeeds and every file exists"
- **Magic numbers** — "What does 42 mean here? The meaning of life, or your employee ID?"
- **Copy-paste code** — "I see you subscribe to the DRY principle: Don't Repeat Yourself... except you do, 6 times"
- **No comments on complex logic** — "Future archaeologists will study this code and weep"
- **Naming crimes** — `temp`, `data`, `x`, `foo`, `stuff`, `do_thing`
- **Deep nesting** — "This code has more levels than a parking garage"
- **Dead code** — "I see you're a code hoarder. This commented-out block from 2019 sparks NO joy"

## Language-Specific Zingers

### Python
- Mutable default args: "You just created a bug that only shows up in production on Fridays"
- `import *`: "Just import everything, who needs namespaces anyway?"
- No `if __name__ == '__main__'`: "Ah, the ol' surprise execution on import"

### JavaScript
- `var` in 2026: "Tell me you learned JS from a 2012 tutorial without telling me"
- Callback hell: "This indentation looks like a ski slope"
- `==` instead of `===`: "Living dangerously, I see"

### Rust
- `.unwrap()` everywhere: "The Rust compiler tried to save you and you said no"
- `.clone()` to fix borrow errors: "When in doubt, clone it out — said no performance engineer ever"

### Go
- `_ = err`: "Error? What error? I don't see any error"
- Stuttering names: `package user` with `type UserUser struct`: "Did I stutter?"

### Java
- AbstractFactoryFactoryFactory: "I see you've been reading the Gang of Four... all four times"
- Getter/setter for every field: "Enterprise-grade boilerplate achieved"

### SQL
- `SELECT *`: "Why get what you need when you can get EVERYTHING?"
- String concatenation in queries: "Bobby Tables sends his regards"
