# Built-in Plugins

Phan ships with over 50 built-in plugins that add optional checks beyond the core analysis. Plugins are disabled by default — you enable the ones that make sense for your project.

## Enabling Plugins

Add plugin names to the `plugins` array in `.phan/config.php`:

```php
'plugins' => [
    'AlwaysReturnPlugin',
    'DuplicateArrayKeyPlugin',
    'PregRegexCheckerPlugin',
    'UnreachableCodePlugin',
    'UseReturnValuePlugin',
],
```

Each entry is either a built-in plugin name (string) or a path to a custom plugin file.

To write your own plugins, see [[Writing Plugins for Phan]].

---

## Recommended Starter Set

These plugins are broadly useful, low-noise, and safe to enable in most projects:

| Plugin | What it catches |
|--------|----------------|
| `AlwaysReturnPlugin` | Functions/methods that don't always return a value but lack `void` return type |
| `DuplicateArrayKeyPlugin` | Duplicate or equivalent array keys; arrays mixing `key => value` with positional values |
| `EmptyStatementListPlugin` | Empty `if`/`for`/`foreach`/`while` bodies (likely bugs) |
| `LoopVariableReusePlugin` | Loop variables reused across iterations without reset |
| `PregRegexCheckerPlugin` | Invalid PCRE regex patterns passed to `preg_*()` functions |
| `PrintfCheckerPlugin` | Mismatched format strings in `printf`, `sprintf`, `sscanf`, etc. |
| `UnreachableCodePlugin` | Syntactically unreachable statements after `return`/`throw`/`die` |
| `UseReturnValuePlugin` | Calls to functions whose return value is always used but is being discarded |

---

## Plugin Reference

### Code Quality

| Plugin | Description | Notes |
|--------|-------------|-------|
| `AlwaysReturnPlugin` | Warns when a function or method may not return a value but has no `void` return type | Complements Phan's built-in return type checks |
| `AddNeverReturnTypePlugin` | Warns when a function or method never returns (infinite loop or always throws) but lacks the `never` return type | Useful when migrating to PHP 8.1+ |
| `DuplicateArrayKeyPlugin` | Detects duplicate or equivalent keys in array literals and duplicate case values in switch statements | Also warns when mixing `key => value` entries with plain positional values |
| `DuplicateExpressionPlugin` | Detects identical expressions in binary operations (e.g. `$x === $x`, `$a || $a`) | |
| `EmptyStatementListPlugin` | Detects empty statement bodies in `if`, `for`, `foreach`, `while`, `switch`, `try` | Deliberate empty bodies can be marked with a comment; configure via `plugin_config['empty_statement_list_ignore_todos']` |
| `EmptyMethodAndFunctionPlugin` | Warns about functions and methods with entirely empty bodies | Useful for finding unimplemented stubs |
| `LoopVariableReusePlugin` | Warns when a loop variable (`$i`, `$key`, etc.) is used after the loop body without being reset | |
| `RedundantAssignmentPlugin` | Detects assignments where the variable already has the assigned value | E.g. `$result = false; if (...) { $result = false; }` |
| `ConstantVariablePlugin` | Detects variables whose value never changes and could be replaced with a constant or literal | High false positive rate; use `constant_variable_detection` config option instead |
| `SimplifyExpressionPlugin` | Suggests simplifications for expressions that are more complex than needed | E.g. `$x > 0 ? true : false` → `$x > 0` |
| `UnreachableCodePlugin` | Detects syntactically unreachable code after `return`, `throw`, `die`, `exit`, `continue`, `break` | |

### Type Safety

| Plugin | Description | Notes |
|--------|-------------|-------|
| `NonBoolBranchPlugin` | Warns when a non-boolean expression is used as a branch condition | High false positive rate; best for strictly-typed codebases |
| `NonBoolInLogicalArithPlugin` | Warns when non-boolean values are used with `&&`, `\|\|`, `xor` operators | High false positive rate |
| `NumericalComparisonPlugin` | Warns when numeric values are compared with `==`/`!=` instead of `===`/`!==` | Use `StrictLiteralComparisonPlugin` for string literals |
| `StrictComparisonPlugin` | Warns about `in_array()` calls without the `$strict = true` parameter | |
| `StrictLiteralComparisonPlugin` | Warns when integer or string literals are compared with loose equality (`==`/`!=`) | High false positive rate; not suitable for all codebases. Emits `PhanPluginComparisonNotStrictForScalarSafe` when the other operand's type makes a strict check equivalent (safe to change mechanically) and `PhanPluginComparisonNotStrictForScalar` otherwise |
| `UnknownElementTypePlugin` | Warns when functions, methods, or properties lack type declarations | Useful for gradually adding type annotations to a codebase |
| `UnknownClassElementAccessPlugin` | Warns when a method call or property access is on a type that Phan couldn't fully resolve | |
| `SuspiciousParamOrderPlugin` | Warns when function arguments appear to be passed in the wrong order based on parameter names | Heuristic; may have false positives |
| `UncoveredEnumCasesInMatchPlugin` | Warns when a `match` expression on an enum or boolean doesn't cover all cases | PHP 8.1+ |

### Security & Unsafe Code

| Plugin | Description | Notes |
|--------|-------------|-------|
| `UnsafeCodePlugin` | Warns about inherently unsafe constructs: `eval()`, `shell_exec()`, backtick operator, `create_function()` | |
| `NoAssertPlugin` | Warns about `assert()` usage | |
| `RemoveDebugStatementPlugin` | Warns about debugging statements left in code: `var_dump()`, `print_r()`, `var_export()`, `debug_backtrace()` | |

### PHPDoc Quality

| Plugin | Description | Notes |
|--------|-------------|-------|
| `HasPHPDocPlugin` | Warns when public methods, functions, or properties lack a doc comment | Configurable: `plugin_config['has_phpdoc_method_ignore_regex']` to skip methods matching a regex; `has_phpdoc_check_duplicates` to also flag duplicate doc comments |
| `PHPDocInWrongCommentPlugin` | Warns when PHPDoc annotations like `@param` or `@return` appear in `/*` or `//` comments instead of `/**` doc comments | Catches a common mistake |
| `PHPDocRedundantPlugin` | Warns when a doc comment only contains `@param`/`@return` annotations that exactly match the function signature and add no information | Supports `--automatic-fix` |
| `PHPDocToRealTypesPlugin` | Suggests converting PHPDoc-only types to native PHP type declarations | E.g. suggests adding `: string` return type when `@return string` is already present. Supports `--automatic-fix` |
| `MoreSpecificElementTypePlugin` | Warns when a return type could be made more specific based on Phan's inferred type | E.g. `@return object` when Phan infers `ArrayObject` |

### Code Style

| Plugin | Description | Notes |
|--------|-------------|-------|
| `WhitespacePlugin` | Warns about tabs, Windows line endings (`\r\n`), and trailing whitespace | Supports `--automatic-fix` to clean up whitespace |
| `ShortArrayPlugin` | Warns about `array()` syntax; suggests `[]` instead | |
| `InlineHTMLPlugin` | Warns about accidental inline HTML or whitespace outside PHP tags | Useful for library code that should never output HTML |
| `NotFullyQualifiedUsagePlugin` | Warns when global functions or constants are used without a leading `\` in namespaced code | Avoids a runtime lookup; slight performance win |
| `PreferNamespaceUsePlugin` | Warns when a fully-qualified class name is used where a `use` statement already exists | |
| `CaseMismatchPlugin` | Warns when a function or class is called with different casing than its declaration | Catches likely typos |
| `DollarDollarPlugin` | Warns about variable variables (`$$var`) | Hard to statically analyze |

### PHPUnit Support

| Plugin | Description | Notes |
|--------|-------------|-------|
| `PHPUnitAssertionPlugin` | Marks PHPUnit assertion methods (`assertTrue`, `assertNull`, etc.) as having side effects so Phan doesn't flag them as unused return values | |
| `PHPUnitNotDeadCodePlugin` | Marks PHPUnit test case classes, test methods (those starting with `test`, or with `@test` or `#[Test]`), data providers (`@dataProvider`, `#[DataProvider]`, `#[DataProviderExternal]`) and hook methods (`@before`, `#[Before]`, `#[AfterClass]`, ...) as referenced | Prevents false positive dead code warnings in PHPUnit tests |

### Framework Support

| Plugin | Description | Notes |
|--------|-------------|-------|
| `LaravelPlugin` | Makes Phan understand Laravel's conventions: the global facade aliases (`\DB`, `\Log`, `\Auth`, ...), `auth()` and the user model of `config/auth.php`, the container keys of `app('cache')`/`resolve()`/`App::make()`, `App::make(Foo::class)`, `now()`/`today()`, the narrowing of `abort_if()`/`abort_unless()`/`throw_if()`/`throw_unless()`, and Eloquent: calls that models forward to their query builder, local scopes, relation properties, and writes to model attributes | Added by `phan --init` when `composer.json` requires `laravel/framework`. Reads the project statically (never runs it). Does nothing without laravel/framework. Eloquent support needs Laravel 11+ (a generic `Eloquent\Builder`) |

#### LaravelPlugin

`LaravelPlugin` reads a Laravel application **without running it**: the configuration files and the framework's files are parsed with php-ast, and only literal values are used (strings, numbers, arrays, `Foo::class`, and the default of `env('NAME', <default>)`). The environment and `.env` are never read, and nothing is included or booted.

What it does:

- **Facade aliases.** The global aliases are registered as class aliases before the analysis (whether or not `enable_class_alias_support` is set), so `\DB::table()`, `\Log::info()` and a parameter typed `\Eloquent` are checked against the real classes. They come from:
  - `Illuminate\Support\Facades\Facade::defaultAliases()` of the installed framework (Laravel 9+),
  - `'aliases'` in `config/app.php`: a literal array, or `Facade::defaultAliases()->merge([...])->toArray()` (also with `->forget(...)`, `->except(...)` or `->only(...)` of literal keys in the chain). Without that key, the framework's base `config/app.php` is used (Laravel 11+, which has the defaults),
  - `extra.laravel.aliases` of the installed packages in `vendor/composer/installed.json` (or the `config.vendor-dir` of `composer.json`), except the packages in `extra.laravel.dont-discover` (`*` disables all of them).

  An alias whose name is a declared class, or whose class is not in the code base, is skipped.
- **`auth()` and the user model.** `auth()` (and `auth(null)`) is `Illuminate\Auth\AuthManager` instead of the `Factory` contract, so `auth()->user()`, `auth()->id()` and `auth()->check()` resolve. The user model is read from `config/auth.php` (merged with the framework's base `config/auth.php` on Laravel 11+): `defaults.guard` → `guards.<guard>.provider` → `providers.<provider>.model`.
  - `auth()->user()`, `Auth::user()`, `$request->user()` (also of a `FormRequest`): `?<model of the default guard>`.
  - `$request->user('admin')`: `?<model of the guard 'admin'>`.
  - `user()` of a guard object (`Auth::guard('admin')->user()`, `auth('admin')->user()`, a `SessionGuard`): the union of the models of all guards (the plugin cannot see which guard the object is).
  - When a model cannot be read (e.g. `'model' => env('AUTH_MODEL')` without a default, a `database` provider, a class that is not in the code base or does not implement `Authenticatable`), the declared type is kept (`?Authenticatable`, or `mixed` for `Request::user()`).
- **Container and helpers.** `app('cache')`, `resolve('config')`, `App::make('cache')` and `App::makeWith('cache', [...])` with one of the framework's container keys (read from `Application::registerCoreContainerAliases()`) are the bound class. `App::make(Foo::class)` is `Foo` (the facade declares `object|mixed`). `now()` and `today()` are `Illuminate\Support\Carbon`.
- **Assertions.** After `abort_unless($cond, ...)` and `throw_unless($cond, ...)`, `$cond` is truthy; after `abort_if($cond, ...)` and `throw_if($cond, ...)`, it is falsey.
- **Eloquent** (Laravel 11 and newer, whose `Illuminate\Database\Eloquent\Builder` is generic; with an older framework nothing changes, because its builder documents its methods with `static` for the model).
  - **Calls that a model forwards to its query builder.** `User::where('email', $email)`, `User::find($id)`, `User::create([...])`, `User::count()` and the same calls on an instance (`$user->where(...)`) are checked and typed as the method that handles them at run time (`Model::__callStatic()` → `Model::__call()` → `newQuery()` → `Builder::__call()`), with the builder's template type `TModel` as the model:
    - a method of the builder: `User::where(...)` is `Builder<User>`, `User::where(...)->first()` is `?User`, `User::create([...])` is `User`, `User::find(1)` is `?User` and `User::find([1, 2])` is `Collection<int, User>` (the builder's conditional return type);
    - a local scope of the model (below);
    - a method of the base query builder in the builder's `$passthru` list: `User::count()` is `int`, `User::exists()` is `bool`;
    - another method of the base query builder, or a dynamic where (`User::whereEmail($email)`): the Eloquent builder.

    The arguments are checked against the parameters of that method (`User::find()` is `PhanParamTooFew`). The builder of a model is `Builder<Model>`, or the application's builder class that the model declares with `newQuery()` or `newEloquentBuilder()` (their declared return types), `#[UseEloquentBuilder(PostBuilder::class)]` on the model's class, or `protected static string $builder = PostBuilder::class;`.
  - **Late static binding.** `parent::first()`, `self::first()` and `static::first()` in a subclass of a model are calls on that subclass: PHP forwards the called class to `__callStatic()` (or `__call()` in an instance method), which creates the query for it. So `parent::first()` in `class Moderator extends User` is `?Moderator`.
  - **Local scopes.** `scopeActive(Builder $query, string $role)` and Laravel 12's `#[Scope] protected function active(Builder $query)` are callable as `User::active('admin')`, `$user->active('admin')` and `User::query()->active('admin')`. The arguments are checked against the scope's parameters after the first, by value (`__call()` gets the arguments in an array, so a reference parameter of the scope gets a copy: `User::tagged('literal')` is fine). The result is the builder when the scope returns nothing or a builder of the same or an unspecified model (declared, or every `return` returns its builder parameter or calls on it, and the body does not change that parameter: no assignment to it, no reference to it, no call that takes it by reference). A scope that uses its builder parameter in any other way than calls declared to return that same builder (`$query->where(...)`) or a returned expression (e.g. `$query->setModel(new Post());` as a statement, passing `$query` to a function or method, a closure that uses it) may change the model of the builder, so its result is not known, even if it is declared `void`. An untyped scope whose body can reach its end (and so returns null) also gives the builder: `if ($x) { return $query->setModel(new Post()); }` gives `Builder<Post>|Builder<User>`. A scope declared or inferred to return a builder of another model (`@return Builder<Post>`, `return $query->setModel(new Post());`), or another builder class of the same model (`@return UserBuilder` for a scope called on a `Builder<User>`), gives that builder, as `Builder::callScope()` returns the scope's result: `User::posts()->first()` is `?Post`, and `User::custom()` keeps the methods of `UserBuilder`. A builder declared as the receiver's builder class or one of its parent classes (`@return Builder` for a scope called on a `UserBuilder`) is the receiver's builder. A builder class whose model is not known (it neither has template arguments nor binds `TModel` with `@extends Builder<User>`) makes the result unknown. Otherwise the result is not known, as for a scope that calls itself or another scope. As in `Model::callNamedScope()`, a `#[Scope]` method is used before `scopeX()`; as in `Builder::__call()`, a scope is used before a method of the base query builder with the same name (`scopeLimit()` for `User::query()->limit('small')`). The `#[Scope]` form no longer gives `PhanAccessMethodProtectedWithCallMagicMethod`, `PhanStaticCallToNonStatic`, `PhanParamTooFew` and `PhanNonClassMethodCall`.
  - **Relation properties.** `$user->posts` for a method `posts()` that returns a relation is the result of the relation: `HasMany<Post, User>` → `Collection<int, Post>`, `BelongsToMany` → `Collection<int, Role>`. For a relation to a single model (`BelongsTo`, `HasOne`, `MorphOne`, `HasOneThrough`), which the framework declares as `?Team`, the property is `Team` **without null**: whether the related row can be missing depends on the schema, which Phan does not see (declare `@property Team|null $team` on the model to have it checked). The type of a relation property is not a real type (the real type is that of `Model::__get()`, which declares none), as for a `@property`. So with `redundant_condition_detection`, `isset($user->team)`, `$user->team ?? $default`, `empty($user->team)`, `$user->team !== null`, `$user->team instanceof Team` and `$user?->team?->name()` are not reported as redundant. `(bool)$user->team?->isActive()` is reported, as it is on a property declared with `@property Team $team`. A `MorphTo` property gets no type from the plugin (its related model is declared as `Model`). The relation is the declared return type of the method if it has template arguments (`@return HasMany<Post, $this>`), or else the relation that its body creates, when the body is `return $this->hasMany(Post::class, ...);` with literal arguments. Calls may follow it (`->latest()`, `->withPivot('role')`) when each is declared to return the same relation (`$this`, `static`, or the same class with the same template arguments) and the method declares the relation class; `->getRelated()->owner()` returns another relation, so that property is not known.
  - **Writes to attributes.** A write to a property that the model's doc comment declares (`@property int $active`, e.g. generated by laravel-ide-helper from the column types) goes through `Model::__set()` → `setAttribute()` (unless a native property of that name, declared by the model, a parent class or a trait, is accessible where it is written: then PHP writes that property, and the mismatch is reported as usual; `$this->count = 'x'` in a model whose parent declares `protected int $count` is reported, while `$model->count = 'x'` from outside the class goes to `__set()` and is not), which stores scalars and null and converts dates. A write of null, a bool, an int, a float, a string or a `DateTimeInterface` is therefore not reported as `PhanTypeMismatchProperty`, `PhanTypeMismatchPropertyReal`, `PhanTypeMismatchPropertyProbablyReal`, `PhanPossiblyNullTypeMismatchProperty`, `PhanPossiblyFalseTypeMismatchProperty` or `PhanPartialTypeMismatchProperty`, nor is any value for an attribute with a cast (`$casts`, or `casts()` returning a literal array) or a set mutator: `setActiveAttribute()`, or `active(): Attribute` whose Attribute has a `set` callable (`Attribute::make(set: ...)`, `Attribute::set(...)`, `new Attribute($get, $set)`, also followed by `->withoutObjectCaching()` or `->shouldCache()`). A get-only accessor (`Attribute::get(...)`, `Attribute::make(get: ...)`) is not a mutator, so an array written to that attribute is still reported. When the body of the method cannot be read statically (e.g. it calls a helper), it is taken to be a mutator and the write is not reported. An array or an object of another class is still reported, as are writes to real declared properties of a model and to other classes. Reads keep the declared type.

When it does not guess:

- The framework's base configuration (Laravel 11+) is used, as the framework does, with either style of `bootstrap/app.php` (`Application::configure()` or `new Application(...)`), unless `bootstrap/app.php` calls `dontMergeFrameworkConfiguration()`, does not exist or cannot be parsed, and only when no class of the application extends the container.
- A config file that exists but cannot be read statically gives nothing; it is never replaced by the base configuration. `return require __DIR__ . '/other.php';` is followed (the other file is parsed, not run) when the path is a literal inside the project.
- If the application extends `Illuminate\Foundation\Application` or `Illuminate\Container\Container`, `app('config')` and the other core keys keep their declared types. A service provider that rebinds a core key is not detected.
- A literal argument is only used when every possible value of the argument is a literal string or null: `app($flag ? 'cache' : null)` is `CacheManager|Application`, and `app($key)` with an unknown string keeps the declared type.
- **Eloquent precedence.** As in PHP, a method that the model has (declared, inherited, or a `@method` of the model's doc comment) is called and keeps its own type: `Team::create()` declared on the model is that method. A method that the model only has as a copy for `@mixin` (e.g. `@mixin \Illuminate\Support\Collection` on a trait of the model, as spatie/laravel-schemaless-attributes has, or `@mixin Builder` or ide-helper's `@mixin IdeHelperUser` on the model) is only a doc comment, and the call goes to the builder: the forwarded method replaces the copy when the builder handles that name. A method that is not accessible from the caller is not forwarded, except a `#[Scope]` method. A declared property or `@property` always wins over a relation property.
- **Eloquent results that are not known** keep the type Phan infers without the plugin, and nothing new is reported for them: a call on a model whose `__call()` or `__callStatic()` is not the framework's (overridden by the model, its base model or a trait: what it handles itself is not known), a call that a builder whose `__call()` is not the framework's would handle there (a scope, a method of the base query builder or a dynamic where; its real methods are still known), a receiver with an alternative that is not a class of the code base (`User|object`, `User|mixed`, `object`, an undeclared class), for calls and relation properties; a method of the base query builder (`User::count()`, `User::whereIn()`) on a model that overrides `newBaseQueryBuilder()` (its scopes and the Eloquent builder's methods are still known); a builder class of the application whose model its `@extends Builder<...>` does not bind (`CustomBuilder<TExtra>` with `@extends Builder<User>` is a builder of `User`; its own template argument is the model only when it is passed to `Builder` as `TModel`); a call whose receiver's model is a template type (`$class::create([])` with `@param class-string<T> $class` and `@template T of User`, or `$model->where()` with `@param T $model`: the model is T, not the bound User, so a generic factory declared `@return T` is not reported; with `class-string<User>` it is still `User`), a call on an abstract model or on `Model` itself (`BaseModel::where()`, `$class::where()` with `class-string<Model>`), a call on a union of models where one of them is not known or has an unknown result, a builder method whose conditional return type the argument types do not decide (`User::find($id)` with `$id` of type `mixed` or `int|array`), a result with a template type that is not resolved, a name that neither builder has (a macro: `User::nonsense()` is not reported, as before), a model whose builder cannot be read (e.g. `#[UseEloquentBuilder]` only on a parent class, which Laravel 12 ignores and Laravel 13 uses), and a relation property of a model whose `__get()` is not the framework's, of a relation whose related class is not a literal, or that a get mutator shadows. Macros, dynamic relations (`resolveRelationUsing()`) and a column with the name of a relation method are not seen. A model whose builder class of the application does not bind `TModel` (`class EntityQueryBuilder extends Builder` without `@extends Builder<Entity>`) forwards to that class, but the builder's own methods then return `mixed` for the model (`Page::where(...)->first()` is `mixed|null`); Phan also reports `PhanGenericMissingParameters` for such a class. Adding `@extends Builder<Page>` (or a template type) to the builder class fixes both.

What it does not do (yet): the types of Eloquent attributes (columns from migrations, `$casts`, accessors; use laravel-ide-helper's `@property` annotations), `$fillable` checks, factories, the higher-order proxies of collections (`$users->each->delete()`), the closure parameter types of `whereHas()`, dead code detection for scopes and relation methods, Livewire, laravel-actions, real-time facades (`Facades\App\Foo`), the container's array access (`$this->app['config']`), keys that service providers bind, and dead code detection for controllers, commands, jobs and the other classes that Laravel calls.

Set `PHAN_DEBUG_LARAVEL_PLUGIN=1` to print what the plugin read and which aliases it skipped.

To enable it in an existing configuration:

```php
'plugins' => [
    // ...
    'LaravelPlugin',
],
```

### Methods & Properties

| Plugin | Description | Notes |
|--------|-------------|-------|
| `PossiblyStaticMethodPlugin` | Warns when a method could be declared `static` because it doesn't use `$this` | |
| `AvoidableGetterPlugin` | Warns when `$this->getProperty()` is called inside the same class where `$this->property` would work directly | |

### Specialized

| Plugin | Description | Notes |
|--------|-------------|-------|
| `PregRegexCheckerPlugin` | Validates PCRE regex patterns in `preg_match()`, `preg_replace()`, etc. | Tests patterns against an empty string to catch syntax errors |
| `PrintfCheckerPlugin` | Validates `printf`/`sprintf`/`sscanf`/`vprintf` format strings against their arguments | Checks argument count, types, and format specifier validity |
| `SleepCheckerPlugin` | Validates `__sleep()` return values | Checks that returned property names actually exist on the class |
| `FFIAnalysisPlugin` | Adds type handling for `FFI\CData` variables | Required for projects using PHP's FFI extension |
| `InvalidVariableIssetPlugin` | Warns when `isset()` is called on a variable that Phan can determine is definitely undeclared | |
| `StaticVariableMisusePlugin` | Warns about potentially misused `static` variables | |
| `DuplicateConstantPlugin` | Warns about constant declarations that duplicate an existing constant | |
| `AddNeverReturnTypePlugin` | Suggests adding `never` return type to functions that never return | PHP 8.1+ |
| `DeprecateAliasPlugin` | Warns about use of deprecated PHP function aliases (e.g. `pos()` instead of `current()`) | |
| `AsymmetricVisibilityPlugin` | Checks usage of asymmetric visibility (`public private(set)`) properties | PHP 8.4+ |
| `UnusedSuppressionPlugin` | Warns when a `@suppress` or `@phan-suppress-next-line` annotation is no longer suppressing anything | **Requires single-process mode** (`'processes' => 1`) |

---

## Plugin-specific Configuration

Some plugins accept configuration via the `plugin_config` key in `.phan/config.php`:

```php
'plugin_config' => [
    // HasPHPDocPlugin: skip methods matching this regex
    'has_phpdoc_method_ignore_regex' => '@^(get|set)[A-Z]@',
    // HasPHPDocPlugin: also check for duplicate doc comments
    'has_phpdoc_check_duplicates' => true,

    // EmptyStatementListPlugin: treat // TODO comments as intentional
    'empty_statement_list_ignore_todos' => true,

    // UseReturnValuePlugin options (see plugin source for full list)
    'use_return_value_verbose' => false,
],
```

Refer to each plugin's source in [`.phan/plugins/`](https://github.com/phan/phan/tree/v6/.phan/plugins) for a full list of supported `plugin_config` keys.

---

## Performance Notes

- Most plugins run inside the per-file worker processes and add negligible overhead.
- **`UnusedSuppressionPlugin`** must run in single-process mode (`'processes' => 1`) because it needs to see all issues before deciding which suppressions are unused. Using it with `--processes N` (N > 1) will produce incorrect results.
- **`PHPDocToRealTypesPlugin`** and **`PHPDocRedundantPlugin`** support `--automatic-fix`, which requires `--force-polyfill-parser` (or `--force-polyfill-parser-with-original-tokens`).
- Enabling many node-visitor plugins (those implementing `PostAnalyzeNodeCapability`) is generally fine — Phan dispatches them in a single AST pass.
