<p align="center">
  <img src="https://raw.githubusercontent.com/nlvm-lang/nlvm.dev/main/brand/nl_logo.svg" width="96" alt="NL logo">
</p>

<h1 align="center">NL</h1>

<p align="center">
  A statically-typed, object-oriented programming language designed for type safety and clarity.
</p>

<p align="center">
  <a href="https://nlvm.dev">nlvm.dev</a> &middot;
  <a href="https://specs.nlvm.dev">specs.nlvm.dev</a>
</p>

---

NL draws from C++ (templates, type system), Java (syntax, file layout), modern PHP (`match`, typed enums), and Kotlin-style null safety with compile-time initialization guarantees.

```
namespace hello;
class Main {
    public static int main(string[] args) {
        system.Out.println("Hello, world!");
        return 0;
    }
}
```

## Repositories

| Repo | Purpose |
|------|---------|
| [nlvm-specs](https://github.com/nlvm-lang/nlvm-specs) | The language specification — syntax, semantics, compiler checks, standard library, VM/bytecode format. No implementation, just the contract. |
| [nlvm](https://github.com/nlvm-lang/nlvm) | The reference implementation in Rust: compiler (`nlc`), bytecode virtual machine (`nlvm`), and YAML test runner (`nltest`). |
| [nlvm-demos](https://github.com/nlvm-lang/nlvm-demos) | Small, runnable example programs showing off language and standard library features. |
| [nlvm.dev](https://github.com/nlvm-lang/nlvm.dev) | Source of the [nlvm.dev](https://nlvm.dev) website. |
| [.github](https://github.com/nlvm-lang/.github) | Organization-wide defaults and this profile page. |

## Where to start

| Goal | Path |
|------|------|
| **Discover NL** | [specs.md](https://specs.nlvm.dev/#/specs) → [showcase.md](https://specs.nlvm.dev/#/showcase) |
| **Try it** | [nlvm-demos](https://github.com/nlvm-lang/nlvm-demos) |
| **Build a compiler/VM** | [nlvm-specs](https://github.com/nlvm-lang/nlvm-specs) → [milestones.md](https://specs.nlvm.dev/#/milestones) |
| **Use the reference implementation** | [nlvm](https://github.com/nlvm-lang/nlvm) |
