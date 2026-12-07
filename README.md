# greeting

A small Actus library, published as `magradze/greeting` to test the Actus
package registry end to end. Its one verb, `hello`, returns a greeting text.

```toml
[dependencies]
greeting = { package = "magradze/greeting", version = "^0.1" }
```

```actus
import greeting;

"""Entry point: print the greeting."""
verb main() {
    erg text: String = greeting::hello();
    println(string: abs text);
}
```
