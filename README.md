# oidc

Lets people log in with an account that they have already, at Google, Microsoft, Keycloak or any other server that knows
OpenID Connect, and tells who they are.

- `Discover` asks a server for its settings, and `NewConfig` adds what it knows about your program.
- `Begin` begins a login and returns the address of the page to send the person to. `End` takes the address that the
  person comes back to, gets the tokens and returns a `Session` with a `Person`.
- A `Person` has `Subject`, `Name` and `Email`, and `Text` and `List` give what else the server says, such as `groups`.
- `Details` asks the server for more, `Refresh` gets new tokens, and `Leave` returns the page that ends the login at the
  server too.
- `Check` does the same for a proof that came in another way, and `CheckAccess` for a token that somebody sent to your
  own service.

Each proof is checked: its signature, who made it, for which program, until when, for which login and for which token. The
keys of the server are kept, and newer ones are looked for when it changes them. Signatures that use the secret of the
program are refused, and so are proofs without a signature.

Keep `Issuer` and `Subject` together to know a person again. Trust an address for mail only when `IsEmailProven` is true.
The name of the server has to be the same everywhere, so the shared address `common` of Microsoft does not work: take the
one of your tenant.

## Use

```
dependency fetch ^0.1.0 registry foundation
dependency oidc ^0.1.0 registry foundation
```

```foundation
import fetch
import oidc

// Prepares the logins of a page.
task prepare() Result<oidc.Config, oidc.Error> {
    const finding = oidc.Discover("https://accounts.google.com", fetch.Usual())
    const found = $finding.wait()
    const provider = found else reason {
        return .Err(reason)
    }
    const back = "https://my.example/back"
    .Ok(oidc.NewConfig(provider, "the id", "the secret", back))
}

// Ends a login with the address that the person came back to.
task welcome(
    $handle oidc.Handle,
    $login oidc.Login,
    $address String
) Result<String, oidc.Error> {
    const ending = handle.End($login, address)
    const done = $ending.wait()
    const session = done else reason {
        return .Err(reason)
    }
    .Ok("Hello " + session.Person.Name)
}
```

`oidc.Open(config)` makes the client, whose `Handle` goes to each task. The `Login` that `handle.Begin` returns stays in
the session of the person until they are back.

The tests check proofs against the examples of the standards and talk to a server that follows a script. All of it was
also tried with the server of zitadel/oidc, with a change of its keys in between.

## License

MIT OR Apache-2.0.
