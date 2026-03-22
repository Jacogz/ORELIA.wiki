# Laravel E-Commerce — Style Guide

> **Project:** Jewelry Store Web Application
> **Stack:** Laravel · PHP · Blade Templates
> **Audience:** All developers contributing to this repository
> **Scope:** Formatting, naming, and syntax conventions. Rules in this document are about how code looks. For architectural and structural rules, see [ProgrammingRulebook.md](./ProgrammingRulebook.md).

---

## Table of Contents

1. [S01 — Naming Conventions](#s01--naming-conventions)
2. [S02 — Explicit Type Hints on All Functions](#s02--explicit-type-hints-on-all-functions)
3. [S03 — Associative Arrays with Typed Suffixes](#s03--associative-arrays-with-typed-suffixes)
4. [S04 — Public Methods: Max 3 Parameters](#s04--public-methods-max-3-parameters)
5. [S05 — Brace Placement](#s05--brace-placement)
6. [S06 — Code Breathing — Blank Lines & Spacing](#s06--code-breathing--blank-lines--spacing)
7. [S07 — Single Quotes Preferred](#s07--single-quotes-preferred)
8. [S08 — Import Frequently-Used Classes Directly](#s08--import-frequently-used-classes-directly)
9. [S09 — Blade Views Indented with 2 Spaces](#s09--blade-views-indented-with-2-spaces)
10. [S10 — Everything in English](#s10--everything-in-english)

---

### S01 — Naming Conventions

**Category:** Style

#### Purpose

Consistent naming eliminates ambiguity and reduces the cognitive load of reading unfamiliar code. The project uses three naming cases with clearly bounded scopes.

| Construct | Convention | Example |
|---|---|---|
| Classes (controllers, models, utils, exceptions) | PascalCase | `ProductController`, `OrderItem`, `CartUtils` |
| Methods and functions | snake_case | `get_featured_products`, `calculate_total` |
| Variables | snake_case | `$featured_products`, `$tax_rate` |
| Database columns | snake_case | `category_id`, `created_at` |
| Blade view files | snake_case | `product_card.blade.php` |
| Route names | dot.notation | `products.show`, `cart.checkout` |

Additional rules:
- Model names are **singular** PascalCase: `Product`, not `Products`.
- Controller names are **singular** PascalCase with the `Controller` suffix: `ProductController`.
- Utils classes use the `Utils` suffix: `PricingUtils`, `CartUtils`.

#### ✅ Correct

```php
class ProductController extends Controller
{
    public function get_featured_products(int $limit): Collection
    {
        $featured_products = Product::where('featured', true)->take($limit)->get();

        return $featured_products;
    }
}
```

#### ❌ Incorrect

```php
class productcontroller extends Controller          // lowercase — wrong
{
    public function getFeaturedProducts($limit)     // camelCase — wrong
    {
        $FeaturedProducts = Product::where('featured', true)->take($limit)->get(); // PascalCase variable — wrong

        return $FeaturedProducts;
    }
}
```

---

### S02 — Explicit Type Hints on All Functions

**Category:** Style / Type Safety

#### Purpose

Every function — public, protected, or private — must declare typed parameters and a typed return value. Explicit typing catches contract violations at runtime and enables static analysis tools (PHPStan, Larastan) to find bugs before they reach production. The return type `void` must be used instead of omitting the return declaration entirely. Avoid `mixed` — if a function genuinely returns different types depending on context, it should be split into two functions.

#### ✅ Correct

```php
public function find_product(int $id): ?Product
{
    return Product::find($id);
}

public function calculate_total(array $items, float $tax_rate): float
{
    $subtotal = array_sum(array_column($items, 'price'));

    return $subtotal * (1 + $tax_rate);
}

private function log_event(string $message, array $context): void
{
    Log::info($message, $context);
}
```

#### ❌ Incorrect

```php
public function find_product($id)               // No types — no contract
{
    return Product::find($id);
}

public function calculate_total($items, $tax_rate)  // Caller has no idea what to pass
{
    return array_sum(array_column($items, 'price')) * (1 + $tax_rate);
}
```

---

### S03 — Associative Arrays with Typed Suffixes

**Category:** Style / Consistency

#### Purpose

When data must be bundled and passed to a consumer (a view, a validator, a session write, a mailable), it must travel in a named associative array using the suffix `_data` and a prefix that identifies the consumer. Anonymous inline arrays passed directly to `view()` or `Validator::make()` are not permitted. This makes the intent of every data bag self-documenting and keeps controllers readable.

| Prefix | Consumer | Example variable |
|---|---|---|
| `view_` | Blade view | `$view_data` |
| `validation_` | `$request->validate()` / `Validator::make()` | `$validation_data` |
| `session_` | `session()` write | `$session_data` |

#### ✅ Correct

```php
$view_data = [
    'product'    => $product,
    'categories' => $categories,
    'page_title' => 'Edit Product',
];

return view('products.edit', $view_data);
```

#### ❌ Incorrect

```php
// Anonymous inline array — intent unclear
return view('products.edit', [
    'product'    => $product,
    'categories' => $categories,
]);

// Variable named $data — tells the reader nothing
$data = ['name' => $request->input('name')];
Validator::make($data, $this->rules());
```

---

### S04 — Public Methods: Max 3 Parameters

**Category:** Style / Readability
**Principle:** Clean Code

#### Purpose

Public-facing methods (public controller methods, public model methods, public util methods) must not accept more than 3 individual parameters. A long parameter list is a signal that the method has too many concerns or that a data structure should be introduced. When more than 3 inputs are needed, they must be bundled into a typed associative array passed as a single `array` parameter, following the naming conventions in S03.

This rule does not apply to private and protected helper methods, where tight internal coupling is acceptable.

#### ✅ Correct

```php
// 2 parameters — fine as-is
public static function apply_discount(float $total, float $discount_pct): float
{
    return round($total * (1 - $discount_pct / 100), 2);
}

// More than 3 inputs — bundled into a named array
public static function build_order_summary(array $order_data): array
{
    // $order_data contains: items, client_id, discount_code, shipping_address, notes
}
```

#### ❌ Incorrect

```php
// 5 individual parameters — bundle into an array instead
public static function build_order_summary(
    array $items,
    int $client_id,
    string $discount_code,
    string $shipping_address,
    string $notes
): array {
    // ...
}
```

---

### S05 — Brace Placement

**Category:** Style

#### Purpose

Brace placement follows a PSR-12 hybrid convention for readability and tooling compatibility.

- **Class and method declarations:** opening brace on the **next line**.
- **Control structures** (`if`, `else`, `elseif`, `foreach`, `while`, `for`, `try`, `catch`): opening brace on the **same line**, one space after the closing parenthesis.

Never omit braces for single-statement control structures.

#### ✅ Correct

```php
class ProductController extends Controller
{
    public function show(int $id): View
    {
        if ($id <= 0) {
            return redirect()->route('products.index');
        }

        foreach ($products as $product) {
            // ...
        }

        try {
            // ...
        } catch (\Exception $e) {
            // ...
        }
    }
}
```

#### ❌ Incorrect

```php
class ProductController extends Controller {    // Brace on same line as class — wrong
    public function show(int $id): View {       // Brace on same line as method — wrong
        if ($id <= 0)                           // Missing braces entirely — wrong
            return redirect()->route('products.index');
    }
}
```

---

### S06 — Code Breathing — Blank Lines & Spacing

**Category:** Style / Readability

#### Purpose

Blank lines must separate logically distinct blocks within a function: setup/input, core operation, and return. A blank line must appear before every `return` statement inside a function body, except when the function body is a single line. Method definitions within a class must be separated by a single blank line. Do not add blank lines inside very short (1–2 line) functions — over-spacing is noise.

#### ✅ Correct

```php
public function apply_discount(Cart $cart, string $coupon_code): RedirectResponse
{
    $coupon = Coupon::where('code', $coupon_code)->firstOrFail();
    $this->validate_coupon($coupon, $cart);

    $cart->apply_coupon($coupon);
    $cart->recalculate_totals();

    return redirect()->route('cart.show');
}
```

#### ❌ Incorrect

```php
public function apply_discount(Cart $cart, string $coupon_code): RedirectResponse
{
    $coupon = Coupon::where('code', $coupon_code)->firstOrFail();
    $this->validate_coupon($coupon, $cart);
    $cart->apply_coupon($coupon);
    $cart->recalculate_totals();
    return redirect()->route('cart.show');  // No breathing room — hard to scan
}
```

---

### S07 — Single Quotes Preferred

**Category:** Style

#### Purpose

Single quotes must be used for all PHP strings that do not require variable interpolation or special escape sequences (`\n`, `\t`). Double quotes are permitted only when the string genuinely requires interpolation or a recognised escape character. This prevents accidental interpolation bugs and keeps strings visually lightweight.

#### ✅ Correct

```php
$status   = 'active';
$currency = 'COP';
$route    = 'products.index';

// Double quotes only when interpolation is genuinely needed
$message = "Welcome back, {$user->get_name()}!";
$newline  = "First line\nSecond line";
```

#### ❌ Incorrect

```php
$status   = "active";    // Double quotes with no interpolation — wrong
$currency = "COP";
$route    = "products.index";
```

---

### S08 — Import Frequently-Used Classes Directly

**Category:** Style / DRY

#### Purpose

Any fully-qualified class or facade used more than once in a file must be imported at the top with a `use` statement. Repeating full namespace paths throughout a file violates DRY, adds visual noise, and makes future namespace refactoring painful. Import only what is used — never import entire namespaces with a wildcard `use`.

#### ✅ Correct

```php
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Redirect;

// Used cleanly throughout the file
Log::info('Order created', ['id' => $order->id]);

return Redirect::route('orders.show', $order->id);
```

#### ❌ Incorrect

```php
// Full namespace paths repeated inline — verbose and fragile
\Illuminate\Support\Facades\Log::info('Order created', ['id' => $order->id]);

return \Illuminate\Support\Facades\Redirect::route('orders.show', $order->id);
```

---

### S09 — Blade Views Indented with 2 Spaces

**Category:** Style / Readability

#### Purpose

All Blade template files (`.blade.php`) must use 2-space indentation. Tabs and 4-space indentation are not permitted in Blade files. Blade templates combine HTML, PHP, and Blade directives across multiple nesting levels — deeper indentation units cause lines to wrap and make nesting hierarchy difficult to read in diffs. Configure your editor to use 2-space soft tabs for `.blade.php` files.

> PHP class files (`.php`) continue to use 4-space indentation per PSR-12.

#### ✅ Correct

```blade
@foreach ($products as $product)
  <div class="product-card">
    <h2>{{ $product->get_name() }}</h2>
    @if ($product->get_stock() > 0)
      <span class="badge badge-green">In Stock</span>
    @else
      <span class="badge badge-red">Out of Stock</span>
    @endif
  </div>
@endforeach
```

#### ❌ Incorrect

```blade
@foreach ($products as $product)
    <div class="product-card">
        <h2>{{ $product->get_name() }}</h2>
        @if ($product->get_stock() > 0)
            <span class="badge">In Stock</span>
        @endif
    </div>
@endforeach
```

---

### S10 — Everything in English

**Category:** Style / Consistency

#### Purpose

All code artifacts must be written in English without exception: variable names, function names, class names, comments, commit messages, migration names, route names, Blade section names, and `setup.txt`. Spanish may appear only in user-facing UI strings rendered in Blade templates (labels, button text, error messages displayed to the user). This ensures the codebase is readable by any developer regardless of language background and keeps tooling operating on predictable identifiers.

#### ✅ Correct

```php
// English identifiers — Spanish only in UI-facing strings
$view_data = [
    'error_message' => 'No se pudo procesar el pedido.',  // UI string — Spanish is fine
    'page_title'    => 'Carrito de Compras',               // UI string — Spanish is fine
];

public function get_featured_products(int $limit): Collection
```

#### ❌ Incorrect

```php
// Spanish identifiers — not permitted anywhere in code
$datos_vista = [
    'mensaje_error' => 'No se pudo procesar el pedido.',
];

public function obtener_productos_destacados(int $limite): Collection
```

---

*For architectural and structural rules, see [ProgrammingRulebook.md](./ProgrammingRulebook.md).*
