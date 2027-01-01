# eider-openapi

**REST services in [Eider](https://github.com/eider-lang/eider-lang) whose OpenAPI 3.1 description can't drift from the code.**

[Guide](docs/guide.md) · [Reference](docs/openapi.md) · [Example service](examples/todo) · [Changelog](CHANGELOG.md)

> [!WARNING]
> **Alpha.** The API changes with Eider's minor versions. Schemas are a subset of JSON Schema: there are no floating-point (`number`)
> schemas and no recursive types. Answers are not checked against the description while the service runs, only in tests that ask for it.

- **One value, three uses.** You register a route together with its operation. That value gives the router its pattern, checks requests and
  produces `GET /openapi.json`.
- **Bad requests never reach your code.** Parameters and JSON bodies are checked first. The answer is a problem+json that lists every error,
  not only the first.
- **Schemas from your types.** Derive them, with the limits you put on the fields. No schema, decoder or encoder is written by hand.
- **Handlers without HTTP.** A handler takes your type and returns your type or an error.
- **Code from a description.** The generator turns an OpenAPI 3 document into types, a server trait and a typed client.

## Get started

```sh
eider new items && cd items
eider add openapi --git https://github.com/eider-lang/eider-openapi.git --version 0.14.0
eider add http --git https://github.com/eider-lang/eider-http.git --version 0.14.0
```

openapi needs no grant. [eider-http](https://github.com/eider-lang/eider-http), which serves it, is granted `clock`, `fs`, `io`, `net` and
`threads`. Then `import openapi`.

## Examples

### A service

```rust
import std.net
import std.task
import http
import http.problem
import http.server
import http.testing
import openapi
import openapi.derive

@[derive(Serialize, Deserialize, Schematic)]
type NewItem = { @[check(min_len = 1, max_len = 100)] name: String }

@[derive(Serialize, Deserialize, Schematic)]
type Item = { id: i64, name: String }

fn app() -> openapi.Service {
    let mut svc = openapi.service("Items API", "1.0.0")
    let item = svc.component("Item", Item.json_schema())
    let create = openapi.op("POST", "/items").operation_id("createItem")
        .body(NewItem.json_schema(), "The new item")
        .returns(201, "The item", item)
    svc.add(create, openapi.json_body(|n: NewItem| -> Result[Item, problem.ApiError] {
        Ok(Item(1, n.name))
    }))
    svc
}

fn main() uses io, net, clock, threads {
    let srv = server.listen(net.ipv4(127, 0, 0, 1, 8080), server.config()).unwrap()
    let stats = srv.serve(app().handler(), task.root()).unwrap()
}

test "a name is required" {
    let c = testing.client(app().handler()).with_header("Content-Type", "application/json")
    assert c.send("POST", "/items", List[], r#"{"name": "lamp"}"#.bytes()).status == 201
    assert c.send("POST", "/items", List[], r#"{"name": ""}"#.bytes()).status == 400
}
```

`eider run main.ei` starts it. The description is at `localhost:8080/openapi.json`, and both mistakes in this request are reported:

```text
$ curl localhost:8080/items -H 'Content-Type: application/json' -d '{"name": "", "color": "red"}'
{"type":"about:blank","title":"Bad Request","status":400,"detail":"the request does not match the API description","errors":[{"in":"body","pointer":"#/name","detail":"must not be empty"},{"in":"body","pointer":"#/color","detail":"is not allowed here"}]}
```

### Code from a document

In a checkout of this repository:

```sh
sh scripts/build.sh
target/bin/eider-openapi gen examples/todo/tests/openapi.golden.json -o api.ei
```

`api.ei` has the types, an `Api` trait to implement and a `Client`. [examples/todo_gen](examples/todo_gen) serves and calls the result.

## What is in the box

| Module | What it does |
|---|---|
| `openapi` | Services, operations, validation, typed handlers, bearer tokens, `/openapi.json` |
| `openapi.schema` | Builds, writes and checks schemas (a subset of JSON Schema 2020-12) |
| `openapi.derive` | Schemas from your types and their `@[serialization(...)]` and `@[check(...)]` attributes |
| `openapi.openrpc` | An OpenRPC document from the trait of an [eider-rpc](https://github.com/eider-lang/eider-rpc) service |
| `openapi.gen` | The code generator behind `eider-openapi gen` |

[examples/todo](examples/todo) is a complete service: bearer tokens, CORS, request ids, an access log, metrics, a timeout per route, and an
end-to-end test that checks the served description against a recorded one.

## Limits

- No `number` schemas and no fractional bounds. Recursive types have no schema.
- A served answer is not validated. `openapi.check_response` does it in tests.
- `max_body` is checked after the server has read the body, up to the server's own limit.
- The generator does not support `number`, `oneOf`/`allOf`/`anyOf` other than nullable, media types other than `application/json`, security
  schemes other than HTTP bearer, recursive schemas or YAML.

The full lists: [Gaps](docs/openapi.md#gaps) and [the generator](docs/openapi.md#code-from-a-document-eider-openapi-gen).

## Development

```sh
sh scripts/build.sh    # fetch the dependencies, check every module, build the generator
sh scripts/test.sh     # build, then run the tests and the examples' tests
```

Toolchains, offline builds and versions: [docs/development.md](docs/development.md).

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
