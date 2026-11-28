# PHP — Short Notes for DSSSB Exam

Concise, exam-focused revision notes covering key **PHP** concepts frequently asked in **DSSSB Computer Science** examinations.

---

## 1. Introduction to PHP & Server-Side Scripting

* **PHP (PHP: Hypertext Preprocessor):** An open-source, server-side scripting language primarily used for dynamic web development and embedded within HTML.
* **Server-Side vs. Client-Side Scripting:**
  * PHP runs on the **web server** (e.g., Apache/Nginx); the browser only receives the generated HTML/output and **cannot** see the raw PHP source code.
  * **Execution Flow:** Browser requests `.php` page $\rightarrow$ Web server invokes PHP engine $\rightarrow$ PHP executes code (and optionally queries a database) $\rightarrow$ Server sends HTML response to browser.
* **File Extension:** Typically `.php` (requires a PHP-enabled web server to execute).

---

## 2. Basic PHP Syntax & Output (`echo` and `print`)

* **PHP Tags:** Standard opening and closing tags are `<?php` and `?>` (short echo tag `<?= $var ?>` outputs an expression directly).
* **Statements:** Every statement ends with a semicolon (`;`).
* **Comments:**
  * Single-line: `// comment` or `# comment`
  * Multi-line: `/* comment */`

### `echo` vs. `print`

| Feature | `echo` | `print` |
| :--- | :--- | :--- |
| **Arguments** | Can take **multiple** comma-separated arguments (`echo "Hi", " there";`) | Accepts **only one** argument (`print "Hi";`) |
| **Return Value** | Has **no** return value | Always returns **`1`** (can be used in expressions) |
| **Performance** | Marginally faster | Slightly slower due to return value |

---

## 3. Variables, Data Types & Superglobals

### Variables & Scope
* Prefixed with `$` and **case-sensitive** (`$name` $\neq$ `$Name`).
* Variable names must start with a letter or underscore (`_`), followed by letters, numbers, or underscores (cannot start with a number).
* **Dynamically Typed:** Variable data type is determined automatically by the assigned value at run time.
* **Scope:**
  * `local`: Declared inside a function; accessible only within that function.
  * `global`: Declared outside functions; accessed inside a function via the `global` keyword or the `$GLOBALS` array.
  * `static`: Local variable that retains its value across multiple calls to the same function.

### Data Types
* **Scalar:** `Integer`, `Float` (Double), `String`, `Boolean` (`true` / `false`).
* **Compound:** `Array`, `Object`.
* **Special:** `NULL` (variable with no value assigned), `Resource` (external reference such as a database connection).

### Superglobal Variables
Built-in associative arrays always accessible in any scope without using `global`:
* `$_GET` — Data sent via URL query string.
* `$_POST` — Data sent via HTTP POST body (e.g., form submissions).
* `$_REQUEST` — Combined data from `$_GET`, `$_POST`, and `$_COOKIE` (order depends on `request_order` in `php.ini`).
* `$_SESSION` — Session variables stored on the server across requests.
* `$_COOKIE` — HTTP cookies sent by the client browser.
* `$_FILES` — Uploaded file information (`name`, `type`, `tmp_name`, `size`, `error`).
* `$_SERVER` — Server and execution environment details (`PHP_SELF`, `REQUEST_METHOD`, etc.).
* `$GLOBALS` — References all global variables in the script.

---

## 4. Operators

* **Arithmetic:** `+`, `-`, `*`, `/` (float division), `%` (modulo/remainder), `**` (exponentiation, PHP 5.6+).
* **Assignment:** `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `.=` (concatenation assignment).
* **String Operator:** `.` (dot) concatenates strings (unlike JS/Java, `+` does not concatenate strings in PHP).
* **Comparison:**
  * `==` (equal value)
  * `===` (**identical:** equal value **and** same data type)
  * `!=` or `<>` (not equal value)
  * `!==` (not identical)
  * `<`, `>`, `<=`, `>=`
  * `<=>` (spaceship operator: returns `-1`, `0`, or `1`)
* **Logical:** `&&` (AND), `||` (OR), `!` (NOT), `xor` (exclusive OR), plus lower-precedence `and` and `or`.
* **Array Operators:** `+` (union), `==` (same key/value pairs), `===` (same pairs in same order and types), `!=`, `<>`, `!==`.

---

## 5. Conditional Statements & Loops

### Conditional Statements
* **`if ... elseif ... else`:** Note that `elseif` is written as one word in standard PHP syntax.
* **`switch (expr)`:** Matches `case` values using loose (`==`) comparison; requires `break` to prevent fall-through.
* **Ternary Operator:** `$res = ($a > $b) ? $a : $b;`
* **Null Coalescing Operator (`??`):** `$user = $_GET['user'] ?? 'Guest';`

### Loops
* `for ($i = 0; $i < 5; $i++) { ... }` — Definite loop.
* `while ($cond) { ... }` — Entry-controlled loop.
* `do { ... } while ($cond);` — Exit-controlled loop (executes at least once).
* `foreach ($arr as $value)` or `foreach ($arr as $key => $value)` — Specifically designed for iterating over arrays/objects.
* Loop control: `break` exits a loop/switch; `continue` skips to the next iteration.

---

## 6. Arrays & Functions

### Types of Arrays
1. **Indexed Array:** Numerically indexed (`$fruits = ["Apple", "Banana"];` — `0`-based by default).
2. **Associative Array:** Named string or integer keys (`$age = ["Amit" => 25, "Riya" => 24];`).
3. **Multidimensional Array:** Arrays containing one or more nested arrays (e.g., matrices/tables).

* **Common Array Functions:** `count($arr)`, `array_push()`, `array_pop()`, `in_array()`, `array_keys()`, `array_values()`, `sort()` (sorts indexed array in ascending order).

### Functions
* Defined using the `function` keyword:
  ```php
  function add($a, $b = 10) {
      return $a + $b;
  }
  ```
* **Pass by Value vs. Pass by Reference:** Arguments are passed **by value** by default; prefixing a parameter with `&` (`function inc(&$x)`) passes **by reference** and modifies the caller's variable directly.

---

## 7. Form Handling, `GET` vs. `POST`, Sessions & Cookies

### Form Handling
* HTML `<form action="process.php" method="POST">` submits inputs (identified by their `name` attribute) to the target PHP script.
* Always sanitize/validate user input (e.g., `htmlspecialchars()`) to prevent XSS attacks.

### `GET` vs. `POST`

| Feature | `GET` | `POST` |
| :--- | :--- | :--- |
| **Data Transmission** | Appended to URL (`?key=value`) | Sent inside HTTP request body |
| **Visibility** | Visible in address bar & browser history | Hidden from URL query string |
| **Data Size Limit** | Restricted by URL length limits | No practical size limit |
| **Security & Caching** | Bookmarkable/cacheable; **not** for passwords | Not bookmarked/cached; suitable for sensitive data & file uploads |
| **Superglobal** | `$_GET` | `$_POST` |

### Sessions vs. Cookies

| Feature | Cookies | Sessions |
| :--- | :--- | :--- |
| **Storage Location** | Stored on the **client (browser)** | Stored on the **server** (linked via a Session ID) |
| **Initialization / Creation** | `setcookie(name, value, expire, path)` (**must** be called before any HTML output) | `session_start()` (**must** be called at the top of the script before output) |
| **Accessing Data** | `$_COOKIE['name']` | `$_SESSION['name']` |
| **Expiration / Cleanup** | Persists until specified expiry timestamp | Ends when browser closes or via `session_unset()` / `session_destroy()` |
