# Hiccup

[![Package Version](https://img.shields.io/hexpm/v/hiccup?style=for-the-badge&color=75618E)](https://hex.pm/packages/hiccup)
[![Hex Docs](https://img.shields.io/website?url=https%3A%2F%2Fhiccup.hexdocs.pm%2F&style=for-the-badge&label=hex&up_message=docs&up_color=FF891F&down_message=not%20found&down_color=lightgrey)](https://hiccup.hexdocs.pm/)
[![Tests](https://img.shields.io/github/actions/workflow/status/whiplash-server/hiccup/test.yml?branch=main&style=for-the-badge&label=tests)](https://github.com/whiplash-server/hiccup/actions/workflows/test.yml)

Problem details (RFC 9457) for Pooka HTTP services. Every error leaves as
an `application/problem+json` object with a type, a title and the status,
and invalid input lists each bad field with a JSON Pointer. Clients can
read problems back.

## Installation

```sh
pooka add hiccup
```

## Usage

```pooka
module main

import hiccup

main() {
  let missing = hiccup.respond(404, "No book has the id 7.")
  assert missing.header("content-type") == Some("application/problem+json")

  let invalid = hiccup.invalid([hiccup.FieldError("#/title", "is required")])
  let assert Ok(problem) = hiccup.from_response(invalid)
  assert hiccup.errors(problem) == [hiccup.FieldError("#/title", "is required")]
}
```

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE).
