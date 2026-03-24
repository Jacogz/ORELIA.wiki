# Laravel E-Commerce — Programming Rulebook

> **Project:** Jewelry Store Web Application
> **Stack:** Laravel · PHP · Blade Templates
> **Audience:** All developers contributing to this repository
> **Scope:** Architectural decisions, structural rules, security, and project standards. Rules in this document have consequences if broken — incorrect behaviour, security vulnerabilities, or compounding technical debt. For formatting and naming conventions, see [StyleGuide.md](./StyleGuide.md).

---

## Table of Contents

### Part I — Architecture
1. [R01 — Controller Structure & `$viewData` Pattern](#r01--controller-structure--viewdata-pattern)
2. [R02 — Utils Scope & Structure](#r02--utils-scope--structure)
3. [R03 — Uniform Error Handling & Logging](#r03--uniform-error-handling--logging)
4. [R04 — Uniform Try-Catch Structure](#r04--uniform-try-catch-structure)
5. [R05 — String-Based Route References](#r05--string-based-route-references)
6. [R06 — Route Definition Standard](#r06--route-definition-standard)
7. [R07 — Mandatory Server-Side Validation](#r07--mandatory-server-side-validation)
8. [R08 — Blade View Inheritance & Layouts](#r08--blade-view-inheritance--layouts)

### Part II — Database & Models
9. [R09 — Mandatory Migrations & Migration Structure](#r09--mandatory-migrations--migration-structure)
10. [R10 — Eloquent `$fillable` on Every Model](#r10--eloquent-fillable-on-every-model)
11. [R11 — Eager Loading When Relationships Are Known](#r11--eager-loading-when-relationships-are-known)
12. [R12 — Getters & Setters for Model Attributes](#r12--getters--setters-for-model-attributes)

### Part III — Security
13. [R13 — Store Only Client ID in Session](#r13--store-only-client-id-in-session)
14. [R14 — Security Baseline (CSRF & XSS)](#r14--security-baseline-csrf--xss)

### Part IV — Project Standards
15. [R15 — Folder Structure](#r15--folder-structure)
16. [R16 — Documentation: `setup.txt` & Code Comments](#r16--documentation-setuptxt--code-comments)

---

## Architecture Overview

This project does not use a dedicated service layer. Business logic is split between two places only:

- **Controllers** — orchestrate the request cycle: receive input, delegate validation, call utils or models, build `$view_data`, return a response.
- **Utils modules** — stateless, static toolboxes for reusable business logic shared across multiple controllers.

If a util function starts needing access to `session()`, `auth()`, or `request()`, that is a signal the logic belongs in the controller. The controller extracts the value and passes it as a plain typed argument to the util.

This architecture is appropriate for the current project scope. Should complexity grow significantly, introducing a service layer is recommended at that point, and utils modules should be migrated accordingly.

---

## Part I — Architecture

---

### R01 — Controller Structure & `$view_data` Pattern

**Category:** Architecture
**Principle:** SRP

#### Purpose

Controllers are responsible for exactly three things: receiving and validating input, coordinating the operation (via models or utils), and returning a response. They must not contain raw business logic. Every response that renders a view must assemble its data into a `$view_data` array before passing it to the view — never pass anonymous inline arrays directly to `view()`.

#### ✅ Correct

```php
public function show(int $id): View
{
    try {
        $product = Product::findOrFail($id);

        $view_data = [
            'product'    => $product,
            'page_title' => $product->get_name(),
        ];

        return view('products.show', $view_data);
    } catch (ModelNotFoundException $e) {
        Log::warning('Product not found', ['id' => $id]);

        return redirect()->route('products.index')->withErrors(['error' => 'Product not found.']);
    }
}
```

#### ❌ Incorrect

```php
// Anonymous inline array — unclear intent, not reusable
public function show($id)
{
    return view('products.show', [
        'product'    => Product::find($id),
        'page_title' => Product::find($id)->name,  // Double query, direct property access
    ]);
}
```

---

### R02 — Utils Scope & Structure

**Category:** Architecture
**Principle:** SRP, DRY, Dependency Inversion

#### Purpose

Utils classes are stateless toolboxes containing reusable, pure business logic. They must never access `session()`, `auth()`, `request()`, or perform database queries directly. All inputs arrive as typed parameters; all outputs are returned values. Methods are `public static`. If a util needs auth or session context, the controller extracts the value and passes it as a plain typed argument.

Utils classes live in `app/Utils/` and are named in PascalCase with the `Utils` suffix (e.g., `PricingUtils`, `CartUtils`).

#### ✅ Correct

```php
// app/Utils/PricingUtils.php
class PricingUtils
{
    public static function calculate_total(array $items, float $tax_rate): float
    {
        $subtotal = array_sum(array_column($items, 'price'));

        return round($subtotal * (1 + $tax_rate), 2);
    }

    public static function apply_discount(float $total, float $discount_pct): float
    {
        return round($total * (1 - $discount_pct / 100), 2);
    }
}

// In the controller — controller resolves auth context, then passes plain values
$client_id = auth()->id();
$total     = PricingUtils::calculate_total($items, 0.19);
```

#### ❌ Incorrect

```php
class PricingUtils
{
    // Util reaching into auth and session — violates statelessness
    public static function calculate_total_for_current_user(): float
    {
        $user  = auth()->user();         // Not allowed in a util
        $items = session('cart_items');  // Not allowed in a util

        return array_sum(array_column($items, 'price'));
    }
}
```

---

### R03 — Uniform Error Handling & Logging

**Category:** Architecture / Reliability
**Principle:** Fail Loudly

#### Purpose

Every operation that can fail (database queries, file I/O, external calls) must be wrapped in a try-catch and must log failures through Laravel's `Log` facade with contextual data. No exception may be silently swallowed. A consistent pattern across the entire application makes debugging predictable and ensures that every failure leaves a trace.

Log levels must be used semantically:

| Level | When to use |
|---|---|
| `Log::info` | Expected successful operations worth recording (order created, user logged in) |
| `Log::warning` | Recoverable or expected failure conditions (record not found, invalid input) |
| `Log::error` | Unexpected failures that indicate a bug or external system failure |

#### ✅ Correct

```php
use Illuminate\Support\Facades\Log;

public function store(Request $request): RedirectResponse
{
    try {
        $order = Order::create($validation_data);
        Log::info('Order created', ['order_id' => $order->id, 'user_id' => auth()->id()]);

        return redirect()->route('orders.show', $order->id);
    } catch (\Exception $e) {
        Log::error('Order creation failed', [
            'error'   => $e->getMessage(),
            'user_id' => auth()->id(),
        ]);

        return redirect()->route('orders.index')->withErrors(['error' => 'Could not place order.']);
    }
}
```

#### ❌ Incorrect

```php
// No try-catch, no logging — failures vanish silently
public function store(Request $request)
{
    $order = Order::create($request->all());

    return redirect('/orders');
}
```

---

### R04 — Uniform Try-Catch Structure

**Category:** Architecture / Reliability

#### Purpose

All try-catch blocks must follow the same structural pattern. The `try` block contains only the operation and its immediate success path. The `catch` block always logs before returning a failure response. Catch the most specific exception type available first; use `\Exception` only as a last-resort fallback. Never nest try-catch blocks inside a single method — extract sub-operations into private helpers if needed.

#### ✅ Correct

```php
try {
    $product = Product::findOrFail($id);
    $product->set_price($new_price);
    $product->save();

    return redirect()->route('products.show', $product->id);
} catch (ModelNotFoundException $e) {
    Log::warning('Product not found', ['id' => $id]);

    return redirect()->route('products.index')->withErrors(['error' => 'Product not found.']);
} catch (\Exception $e) {
    Log::error('Product update failed', ['id' => $id, 'error' => $e->getMessage()]);

    return redirect()->route('products.index')->withErrors(['error' => 'Update failed.']);
}
```

#### ❌ Incorrect

```php
// Nested try-catch — never do this
try {
    try {
        $product = Product::findOrFail($id);
        try {
            $product->set_price($new_price);
        } catch (\Exception $e) { }     // Swallowed exception — never do this
    } catch (\Exception $e) { }
} catch (\Exception $e) { }
```

---

### R05 — String-Based Route References

**Category:** Architecture
**Principle:** Open/Closed, Loose Coupling

#### Purpose

Routes must always be referenced by their named string identifier via `route()` or `redirect()->route()`. Controller classes must never be imported into other controllers for the purpose of referencing them as route targets. This keeps the routing layer decoupled from the controller layer and makes route refactoring a single-file change with no cascading import updates.

#### ✅ Correct

```php
// In a controller
return redirect()->route('products.show', ['id' => $product->id]);

// In Blade
<a href="{{ route('products.show', $product->id) }}">View Product</a>
```

#### ❌ Incorrect

```php
use App\Http\Controllers\ProductController;

// Importing a controller just to reference it as a route target — wrong
return redirect()->action([ProductController::class, 'show'], ['id' => $product->id]);

// Hardcoded URL — breaks on any route change
return redirect('/products/' . $product->id);
```

---

### R06 — Route Definition Standard

**Category:** Architecture

#### Purpose

All routes must be explicitly named in `web.php` using `->name()`, following the `resource.action` dot notation. Route files must contain only route declarations — no logic, no closures with business operations. Routes must be grouped by resource and listed in a consistent order: `index`, `create`, `store`, `show`, `edit`, `update`, `destroy`.

#### ✅ Correct

```php
// web.php — grouped by resource, consistently ordered, all named
use App\Http\Controllers\ProductController;

Route::get('/products',           [ProductController::class, 'index'])->name('products.index');
Route::get('/products/create',    [ProductController::class, 'create'])->name('products.create');
Route::post('/products',          [ProductController::class, 'store'])->name('products.store');
Route::get('/products/{id}',      [ProductController::class, 'show'])->name('products.show');
Route::get('/products/{id}/edit', [ProductController::class, 'edit'])->name('products.edit');
Route::put('/products/{id}',      [ProductController::class, 'update'])->name('products.update');
Route::delete('/products/{id}',   [ProductController::class, 'destroy'])->name('products.destroy');
```

#### ❌ Incorrect

```php
// Unnamed routes — cannot be safely referenced elsewhere
Route::get('/products', [ProductController::class, 'index']);

// Logic inside web.php — belongs in a controller
Route::get('/products', function () {
    $products = Product::all();
    return view('products.index', ['products' => $products]);
});
```

---

### R07 — Mandatory Server-Side Validation

**Category:** Architecture / Security

#### Purpose

All user input must be validated on the server before any processing or persistence. Validation is performed using Laravel's `$request->validate()` inline in the controller method. This is the practical choice for a project of this scope — dedicated `FormRequest` classes are permitted for particularly complex forms but are not required. Validation must always be the first operation in a method, before any business logic. Never use `$request->all()` for writes without validation.

The validated array returned by `$request->validate()` must be stored in a `$validation_data` variable (see S03 in the Style Guide).

#### ✅ Correct

```php
public function store(Request $request): RedirectResponse
{
    $validation_data = $request->validate([
        'name'        => ['required', 'string', 'max:255'],
        'price'       => ['required', 'numeric', 'min:0'],
        'stock'       => ['required', 'integer', 'min:0'],
        'category_id' => ['required', 'exists:categories,id'],
    ]);

    try {
        $product = Product::create($validation_data);
        Log::info('Product created', ['product_id' => $product->id]);

        return redirect()->route('products.show', $product->id);
    } catch (\Exception $e) {
        Log::error('Product creation failed', ['error' => $e->getMessage()]);

        return redirect()->route('products.create')->withErrors(['error' => 'Could not create product.']);
    }
}
```

#### ❌ Incorrect

```php
public function store(Request $request): RedirectResponse
{
    // Using raw request data for a write — no validation
    $product = Product::create($request->all());

    return redirect()->route('products.index');
}
```

---

### R08 — Blade View Inheritance & Layouts

**Category:** Architecture / DRY

#### Purpose

All Blade views must use template inheritance. A master layout must be defined in `resources/views/layouts/app.blade.php` and every page view must extend it using `@extends`, filling named sections with `@section`/`@endsection`. No view may duplicate HTML structure (doctype, `<head>`, `<nav>`, `<footer>`) that belongs in the layout. Reusable partials must be extracted to `resources/views/partials/` and included with `@include`.

#### ✅ Correct

```blade
{{-- resources/views/layouts/app.blade.php --}}
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>@yield('title') — Jewelry Store</title>
    @vite(['resources/css/app.css', 'resources/js/app.js'])
  </head>
  <body>
    @include('partials.nav')
    <main>
      @yield('content')
    </main>
    @include('partials.footer')
  </body>
</html>

{{-- resources/views/products/show.blade.php --}}
@extends('layouts.app')

@section('title', $product->get_name())

@section('content')
  <h1>{{ $product->get_name() }}</h1>
  <p>{{ $product->get_price() }}</p>
@endsection
```

#### ❌ Incorrect

```blade
{{-- Duplicating the full HTML shell in every view — wrong --}}
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Product Detail</title>
    <link rel="stylesheet" href="/css/app.css">
  </head>
  <body>
    <nav>...</nav>
    <h1>{{ $product->get_name() }}</h1>
    <footer>...</footer>
  </body>
</html>
```

---

## Part II — Database & Models

---

### R09 — Mandatory Migrations & Migration Structure

**Category:** Database

#### Purpose

Every database schema change must be made through a Laravel migration file. Direct edits to the database schema via a GUI, manual SQL, or `tinker` are strictly prohibited. Migrations are the single source of truth for the database structure and must be committable, reversible, and reproducible on any environment.

Every migration must follow this structure:
- `up()` applies the change.
- `down()` fully reverses `up()`. Never leave `down()` empty.
- `$table->timestamps()` is required on every new table.
- Foreign keys must use `foreignId()->constrained()`, not raw integer columns.
- Column names in `snake_case`.

#### ✅ Correct

```php
public function up(): void
{
    Schema::create('products', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->text('description')->nullable();
        $table->unsignedDecimal('price', 10, 2);
        $table->unsignedInteger('stock')->default(0);
        $table->foreignId('category_id')->constrained()->cascadeOnDelete();
        $table->timestamps();
    });
}

public function down(): void
{
    Schema::dropIfExists('products');
}
```

#### ❌ Incorrect

```php
public function up(): void
{
    Schema::create('products', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->integer('categoryId');  // camelCase column, raw integer, no foreign key constraint
        // Missing timestamps
    });
}

public function down(): void
{
    // Empty — schema cannot be rolled back
}
```

---

### R10 — Eloquent `$fillable` on Every Model

**Category:** Database / Security
**Principle:** Explicit over implicit

#### Purpose

Every Eloquent model must declare a `$fillable` array listing every column that is permitted for mass assignment. Using `$guarded = []` (allow all) is prohibited. This protects against mass-assignment vulnerabilities where a malicious request could inject unexpected fields (e.g., `is_admin`, `price`) into a `create()` or `update()` call, even after server-side validation. The `$fillable` list also serves as documentation of what each model owns.

#### ✅ Correct

```php
class Product extends Model
{
    protected $fillable = [
        'name',
        'description',
        'price',
        'stock',
        'category_id',
    ];
}
```

#### ❌ Incorrect

```php
class Product extends Model
{
    // No $fillable declared — all columns open to mass assignment
}

class Product extends Model
{
    protected $guarded = [];  // Explicitly disabling all protection — never do this
}
```

---

### R11 — Eager Loading When Relationships Are Known

**Category:** Database / Performance

#### Purpose

Whenever a controller or util loads a collection of models and the code will access a relationship on those models, the relationship must be eager-loaded using `with()` at query time. Accessing a relationship inside a loop without eager loading fires one additional SQL query per iteration (the N+1 problem), which silently degrades performance as data grows.

For filtering and querying, use `where()` chains directly on the Eloquent query builder. Do not define Eloquent query scopes — keep all query logic explicit and visible in the controller or util where it is used.

#### ✅ Correct

```php
// Relationship is known before the loop — eager-load it
$orders = Order::with('client')->where('status', 'pending')->get();

foreach ($orders as $order) {
    $client_name = $order->client->get_name();  // No extra query fired
}

// Filtering inline — explicit and readable
$featured = Product::where('featured', true)->where('stock', '>', 0)->get();
```

#### ❌ Incorrect

```php
// No eager loading — fires one query per order in the loop
$orders = Order::where('status', 'pending')->get();

foreach ($orders as $order) {
    $client_name = $order->client->get_name();  // SELECT fires here, for every iteration
}
```

---

### R12 — Getters & Setters for Model Attributes

**Category:** Database / Encapsulation
**Principle:** OCP, SRP

#### Purpose

Model attributes must never be accessed or mutated directly using property syntax (`$model->attribute`) outside of the model class itself. All external reads go through explicit getter methods; all external writes go through explicit setter methods. This allows the model to own its validation and transformation logic, makes attribute renaming a single-file change, and enforces consistent encapsulation across every caller.

- Getter methods: `get_{attribute}()` — typed return value.
- Setter methods: `set_{attribute}()` — typed parameter, validates input, returns `void`.

#### ✅ Correct

```php
// In the Product model
public function get_name(): string
{
    return $this->name;
}

public function set_price(float $price): void
{
    if ($price < 0) {
        throw new \InvalidArgumentException('Price cannot be negative.');
    }

    $this->price = $price;
}

// In the controller — always through getters and setters
$name = $product->get_name();
$product->set_price(149900.00);
$product->save();
```

#### ❌ Incorrect

```php
// Direct property access — bypasses encapsulation
$name = $product->name;

// Direct mutation — model cannot validate
$product->price = -50;
$product->save();
```

---

## Part III — Security

---

### R13 — Store Only Client ID in Session

**Category:** Security

#### Purpose

The session must store only the authenticated client's integer ID. No other client attributes (name, email, role, cart contents) may be persisted to the session. Rich session objects become stale when the database record changes, bloat session storage, and create security risks if session data is exposed. Any attribute needed after session lookup must be freshly fetched from the database using the stored ID.

Flash messages (`withErrors`, `with('success', ...)`) are exempt as they are consumed and discarded in a single request cycle.

#### ✅ Correct

```php
// After authentication — store only the ID
session(['client_id' => $client->getId()]);

// In subsequent requests — always fetch fresh from the database
$client      = Client::findOrFail(session('client_id'));
$client_name = $client->get_name();
```

#### ❌ Incorrect

```php
// Storing the full object — stale data risk
session(['client' => $client]);

// Storing multiple attributes — redundant and drifts from the database
session([
    'client_id'    => $client->getId(),
    'client_name'  => $client->get_name(),   // Stale if name changes
    'client_role'  => $client->get_role(),   // Security risk if role changes
]);
```

---

### R14 — Security Baseline (CSRF & XSS)

**Category:** Security

#### Purpose

Two security mechanisms are non-negotiable for every form and every output in this application.

**CSRF:** Every HTML form that submits data must include `@csrf`. Laravel's `VerifyCsrfToken` middleware is active by default — never disable it or exclude routes from it without explicit documented justification approved by the team.

**XSS:** All user-supplied data rendered in Blade must use `{{ }}` (escaped output). Raw `{!! !!}` output is permitted only for trusted, internally generated HTML. Never use `{!! !!}` on any value that originated from user input.

#### ✅ Correct

```blade
{{-- CSRF token in every form --}}
<form method="POST" action="{{ route('orders.store') }}">
  @csrf
  <input type="text" name="address" value="{{ old('address') }}">
  <button type="submit">Place Order</button>
</form>

{{-- Escaped output — safe for all user-supplied content --}}
<p>{{ $product->get_name() }}</p>
<p>{{ $client->get_address() }}</p>
```

#### ❌ Incorrect

```blade
<form method="POST" action="/orders">
  {{-- Missing @csrf — vulnerable to cross-site request forgery --}}
  <input type="text" name="address">
</form>

{{-- Unescaped user content — XSS vulnerability --}}
{!! $product->get_description() !!}
```

---

## Part IV — Project Standards

---

### R15 — Folder Structure

**Category:** Project Standard

#### Purpose

A predictable folder structure allows any developer to locate any file without asking. The structure below is mandatory. New files must be placed in their designated location — do not create ad-hoc folders at the root of `app/` or `resources/`.

```
app/
├── Http/
│   ├── Controllers/      # One controller per resource (singular PascalCase)
│   └── Middleware/
├── Models/               # Eloquent models (singular PascalCase)
└── Utils/                # Stateless utility classes (*Utils.php)

resources/
└── views/
    ├── layouts/          # app.blade.php and any other master layouts
    ├── partials/         # Reusable partial templates (nav, footer, alerts)
    ├── components/       # Blade x-components
    └── {resource}/       # One folder per resource (products/, orders/, cart/)

database/
├── migrations/           # All schema changes — no exceptions
└── seeders/

routes/
└── web.php               # All routes — grouped by resource, all named

public/                   # Compiled assets only — no raw source files
```

---

### R16 — Documentation: `setup.txt` & Code Comments

**Category:** Project Standard

#### Purpose

Every developer must be able to clone the repository and get the application running without asking anyone for help. The `setup.txt` file at the project root is the single source of truth for local environment setup.

Code comments explain *why*, not *what* — the code itself explains what it does; comments explain the reasoning behind non-obvious decisions. Do not comment obvious code.

#### `setup.txt` must include

1. PHP version and required extensions.
2. Node.js version (for Vite/asset compilation).
3. Step-by-step commands from `git clone` to `php artisan serve`.
4. Every `.env` variable that must be set manually, with safe example values. Never commit real credentials.
5. Any seeder commands needed to have usable local data.

#### ✅ Correct `setup.txt`

```
SETUP — Jewelry Store E-Commerce
==================================
Requirements
------------
PHP 8.2+ with extensions: mbstring, pdo_mysql, openssl, tokenizer, xml
Node.js 20+
MySQL 8+

Steps
-----
1. git clone <repo-url> && cd <project-folder>
2. cp .env.example .env
3. Set in .env: DB_DATABASE, DB_USERNAME, DB_PASSWORD
4. composer install
5. npm install && npm run build
6. php artisan key:generate
7. php artisan migrate
8. php artisan db:seed
9. php artisan serve
```

#### ✅ Correct comment usage

```php
/**
 * Handles product creation, update, and removal for the admin panel.
 */
class ProductController extends Controller
{
    public function store(Request $request): RedirectResponse
    {
        // Validate before anything else — never trust raw request data
        $validation_data = $request->validate([...]);

        // Price is stored in cents to avoid floating-point rounding errors at checkout
        $validation_data['price'] = (int) round($request->input('price') * 100);
    }
}
```

#### ❌ Incorrect comment usage

```php
// Get the product   <- states what the code already says — useless
$product = Product::findOrFail($id);

// Loop through products   <- equally useless
foreach ($products as $product) {
```

---

*For formatting and naming conventions, see [StyleGuide.md](./StyleGuide.md).*
