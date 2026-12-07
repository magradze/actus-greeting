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

## Publishing

Tag the commit `v<version>` and push the tag, then publish from a terminal:

```sh
actus login
actus publish --package magradze/greeting
```

The workflow `publish` does the same from GitHub Actions without a token
(trusted publishing); run it by hand on the tag.
