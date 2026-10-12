---
title: CARL
---

# CARL

[Repository](https://github.com/KagonKhan/CARL) · [← back](/)

**C**onfiguration **A**nd **R**epresentation **L**ibrary — a C++17 library for parsing YAML
configuration files into strongly-typed C++ structures.

You declare the shape of your config as a tree of `ConfigValue`, `ConfigGroup`, and `ConfigMap`
members, call `parse()`, then `validate()`. Access is type-safe, required fields are enforced, and
the whole tree can be printed with its provenance for debugging.

```cpp
struct AppConfig : CARL::ConfigGroup {
    CARL::ConfigValue<std::string> host    {"host"};
    CARL::ConfigValue<int>         port    {"port"};
    CARL::ConfigValue<int>         timeout {"timeout", CARL::Default<int>{30}};

    AppConfig() : CARL::ConfigGroup("server") {
        registerEntries(host, port, timeout);
    }
};

AppConfig cfg;
cfg.parse(YAML::LoadFile("config.yaml"));

auto result = cfg.validate();
if (!result.correct) {
    for (auto const& err : result.errors) std::cerr << err << "\n";
    return 1;
}

std::cout << *cfg.host << ":" << *cfg.port << "\n";
```

```yaml
server:
  host: localhost
  port: 8080
```

---

## The design decision it's built around

Config errors come in batches. A user who mistyped one key has usually mistyped three, and a library
that throws on the first one turns fixing a config into a game of whack-a-mole — edit, re-run, get
the next error, repeat.

So CARL splits its failure modes by *who is at fault*:

| Situation | Behaviour |
|---|---|
| YAML is structurally wrong (sequence where a map was expected) | throws `ParsingError` |
| Field type mismatch (`port: notanumber` for `ConfigValue<int>`) | throws `ParsingError` |
| Duplicate `id` in an `ID_LIST` map | throws `ParsingError` |
| Required field absent | collected into `ValidationResult::errors` |
| Accessing an unset value | `assert` in debug builds — validate first |

Structural damage means the document isn't the shape it claims to be, and nothing useful can
continue. A missing field is just a missing field: note it, keep going, and hand back the complete
list at the end with fully-qualified names.

```
cameras[1].model: is missing
server.port: is missing
```

Unknown YAML keys are ignored rather than rejected, which keeps a config forward-compatible with
binaries that don't know about a newer option yet.

---

## The three building blocks

### `ConfigValue<T>` — a single typed field

```cpp
CARL::ConfigValue<int>         port    {"port"};                              // required
CARL::ConfigValue<int>         retries {"retries", CARL::Required::NO};       // optional
CARL::ConfigValue<std::string> mode    {"mode", CARL::Default<std::string>{"fast"}};
```

Read it with `operator*`, `operator->`, or `.value()`:

```cpp
int         p   = *cfg.port;
std::string m   = cfg.mode.value();
std::size_t len = cfg.name->size();
```

### `ConfigGroup` — a named section

Subclass, declare members, register them:

```cpp
struct DatabaseConfig : CARL::ConfigGroup {
    CARL::ConfigValue<std::string> host {"host"};
    CARL::ConfigValue<int>         port {"port"};

    DatabaseConfig() : CARL::ConfigGroup("database") {
        registerEntries(host, port);
    }
};
```

The one thing to get right is whether a group has a name. A **named** group parses from
`node["database"]` — use it for top-level sections and any nested group matching a distinct YAML
key. A **nameless** group (`ConfigGroup("")`) parses from the current node directly — use it for the
root config object, and for entries inside a `ConfigMap`, where the map has already positioned the
node.

A group constructed with `Required::NO` validates fine even when its key is absent entirely.

### `ConfigMap<Group, KeyType>` — a keyed collection

Two modes, depending on where the key lives. `MapType::ID_LIST` takes a sequence and uses each
entry's `id` field as the key:

```cpp
CARL::ConfigMap<CameraEntry> cameras {"cameras", CARL::MapType::ID_LIST};
```

```yaml
cameras:
  - id: 1
    model: AXIS-P3245
  - id: 2
    model: AXIS-Q6135
```

`MapType::STANDARD` keys by the YAML key names instead:

```cpp
CARL::ConfigMap<CameraEntry, std::string> cameras {"cameras"};
```

```yaml
cameras:
  front:
    model: AXIS-P3245
  rear:
    model: AXIS-Q6135
```

---

## Custom types are a two-item contract, checked at compile time

Any type works in a `ConfigValue<T>` given exactly two things: a `YAML::convert<T>` specialization
so it can be decoded, and an `operator<<` so it can be printed. Both are enforced by `static_assert`
rather than discovered at runtime.

```cpp
struct Color { std::uint8_t r{0}, g{0}, b{0}; };

inline std::ostream& operator<<(std::ostream& os, Color const& c) {
    return os << "r: " << (int)c.r << "\ng: " << (int)c.g << "\nb: " << (int)c.b;
}

namespace YAML {
    template <> struct convert<Color> {
        static bool decode(Node const& node, Color& c) {
            c.r = node["r"].as<std::uint8_t>();
            c.g = node["g"].as<std::uint8_t>();
            c.b = node["b"].as<std::uint8_t>();
            return true;
        }
    };
}

CARL::ConfigValue<Color> led {"led", CARL::Default<Color>{Color{0, 255, 0}}};
```

The detection is the usual `void_t` SFINAE pair, exposed as one flag a user can assert on directly
before their type reaches a config tree:

```cpp
static_assert(CARL::is_carl_parseable<Color>, "Color needs YAML::convert<> and operator<<");
```

Multi-line output is fine — `printTo()` reindents it to match the tree it's nested in.

---

## Debug printing carries provenance

```cpp
cfg.printTo(std::cout, "");
```

```
server:
  host: localhost
  port: 8080
  timeout: 30 (default)
  api_key: <missing>
```

The annotations are the point. "Which of these did I actually set, which fell back to a default, and
which is missing entirely" is the question you have when a config-driven program misbehaves, and it
is not answerable by looking at the YAML file alone — particularly once layering is involved.

---

## Layered configuration

`parse()` is designed for overwriting. Call it repeatedly and each pass overwrites only the fields
it actually contains, so a base file plus a per-environment override is just two calls:

```cpp
cfg.parse(YAML::LoadFile("base.yaml"));
cfg.parse(YAML::LoadFile("override.yaml"));
```

Validation happens once, over the merged result.

---

## Stack

C++17, [yaml-cpp](https://github.com/jbeder/yaml-cpp) 0.9.0 for parsing, [fmt](https://fmt.dev)
12.1.0 for error formatting, GoogleTest 1.14.0 for the suite. Conan 2 and CMake 3.23+.

**174 test cases** across parsing, validation, printing, maps, custom-type extension, integration,
fuzzing, and death tests.

```bash
conan install . --build=missing
cmake --preset conan-release
cmake --build --preset conan-release
ctest --preset conan-release
```

Consumers link one target:

```cmake
find_package(carl REQUIRED)
target_link_libraries(my_target PRIVATE carl::carl)
```
