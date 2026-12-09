<p align="center">
  <picture>
    <source srcset="../assets/header.svg" type="image/svg+xml">
    <img src="../assets/header.png" alt="midad: Markdown files that run. A terminal showing midad run hello.md printing 10.">
  </picture>
</p>

<h1 align="center">midad</h1>

<p align="center">Markdown files that run.</p>

midad is an open-source programming language whose source files are Markdown. A `.md` file with an `midad:` header is a program: the prose is documentation, and the fenced blocks are the program.

````md
---
midad: "0.1"
module: hello
---

# Hello

```fn
function total(n: number): number {
  let i = 0;
  let sum = 0;
  while (i < n) {
    sum = sum + i;
    i = i + 1;
  }
  return sum;
}
```

```exec
print(str(total(5)));
```
````

```console
$ midad run hello.md
10
```

## Install

Linux and macOS, one line:

```sh
curl -fsSL https://midad.dev/install.sh | sh
```

On macOS you can also use Homebrew: `brew install midadlang/tap/midad`. Windows is not supported; run the same line inside WSL.

## Try it without installing

The playground runs midad in the browser: https://midad.dev/docs/playground/

## Read more

- Docs: https://midad.dev/docs/
- Changelog: https://midad.dev/changelog/
- Source: https://github.com/midadlang/midad
- Contributing: https://github.com/midadlang/midad/blob/main/CONTRIBUTING.md

MIT licensed.
