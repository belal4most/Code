# 🐍 Python Functions: Comprehensive Notes & Practice Questions  
*Compiled for Wednesday, January 28, 2026 | Knowledge cutoff: 2026*

---

## 📚 Table of Contents
1. [Definition & Purpose](#1-definition--purpose-of-functions)  
2. [Syntax & Naming Conventions](#2-function-syntax-and-naming-conventions)  
3. [Parameters & Arguments](#3-parameters-and-arguments)  
4. [Return Statements](#4-return-statements-and-multiple-return-values)  
5. [Scope & Lifetime](#5-scope-and-lifetime-of-variables)  
6. [Docstrings](#6-docstrings-and-function-documentation)  
7. [Type Hints](#7-type-hints-and-annotations)  
8. [Lambda Functions](#8-lambda-anonymous-functions)  
9. [Recursion](#9-recursion)  
10. [Higher-Order Functions & Decorators](#10-higher-order-functions-and-decorators)  
11. [Common Mistakes & Best Practices](#11-common-mistakes-and-best-practices)  
12. [Functions in Pandas](#12-use-of-functions-in-pandas)  
13. [Appendix: Answer Key](#appendix-answer-key)  

---

## 1. Definition & Purpose of Functions
### 📝 Core Concepts
- **What**: Reusable block of code performing a specific task. Executed only when *called*.
- **Why**:
  - ✅ **Modularity**: Break complex logic into manageable units
  - ✅ **DRY Principle**: Eliminate duplication
  - ✅ **Readability**: Self-documenting via descriptive names
  - ✅ **Testability**: Isolate units for testing
  - ✅ **Abstraction**: Hide implementation details
- **Basic Anatomy**:
  ```python
  def function_name(parameters):
      """Docstring (PEP 257)"""
      # Body
      return result  # Optional
  ```

### ❓ Practice Questions
| # | Question |
|---|----------|
| **1.1** | Write `add_numbers(a, b)` returning sum. Call with `5, 3` and print result. |
| **1.2** | Convert this repeated block into `print_greeting(name)`:<br>`print("Hello, Alice!")`<br>`print("Welcome to the program.")` |
| **1.3** | Explain DRY principle with a short code example where a function avoids duplication. |
| **1.4** | What’s the difference between a *function* and a *method*? |
| **1.5 (Adv)** | Write `describe_function(func)` that prints another function’s `__name__` and `__doc__`. Test with a sample function. |

---

## 2. Function Syntax & Naming Conventions
### 📝 Core Concepts
- **Syntax**: `def name(params):` → indented body
- **PEP 8 Naming**:
  - ✅ `snake_case` (e.g., `calculate_total`)
  - ✅ Verbs for actions (`validate_input`), nouns for factories (`create_user`)
  - ❌ Avoid single letters (except trivial loops), reserved words, shadowing built-ins (`list`, `str`)
  - 🔒 Prefix internal helpers with `_` (e.g., `_compute_hash`)
- **Length**: Prefer ≤20 lines; single responsibility principle

### ❓ Practice Questions
| # | Question |
|---|----------|
| **2.1** | Fix syntax errors:<br>`def 2nd_place_winner name, score=0`<br>`    print(name + " scored " + score)` |
| **2.2** | Rename `def f(x): return x*2` with PEP 8 compliance. Suggest 2 context-specific names. |
| **2.3** | Write `compute_circle_circumference(radius: float) -> float` with docstring. |
| **2.4** | What’s the *practical* max recommended function length? Why? |
| **2.5 (Adv)** | Write `_internal_helper()` and explain when `_` prefix is appropriate. |

---

## 3. Parameters & Arguments
### 📝 Core Concepts
| Type | Syntax | Notes |
|------|--------|-------|
| Positional | `def f(a, b)` | Matched by order |
| Keyword | `f(b=2, a=1)` | Explicit, order-independent |
| Default | `def f(a, b=10)` | Evaluated **once** at definition (⚠️ mutable default trap) |
| `*args` | `def f(*args)` | Collects extra positional → tuple |
| `**kwargs` | `def f(**kwargs)` | Collects extra keyword → dict |
| Keyword-only | `def f(*, kw)` | Must use keyword after `*` |
| Positional-only | `def f(x, /)` | Python 3.8+; before `/` |

**Parameter Order**:  
`pos_only, /, pos_or_kwd, *args, kw_only, **kwargs`

### ❓ Practice Questions
| # | Question |
|---|----------|
| **3.1** | Write `greet(first, last, greeting="Hello")`. Call with positional args, then mixed. |
| **3.2** | Create `sum_all(*numbers)` returning sum of any numeric args. Test with 0, 1, 5 args. |
| **3.3** | Write `print_info(**details)` printing all key-value pairs. Call with `name="Alice", age=30`. |
| **3.4** | Explain bug & fix:<br>`def add_item(item, items=[]): items.append(item); return items` |
| **3.5** | Define `process(a, b, *args, c, d=10, **kwargs)`. Call demonstrating all parameter types. |
| **3.6 (Adv)** | Write `safe_divide(x, y, /, *, precision=2)` using positional-only (`/`) and keyword-only (`*`). Round result. Why enforce this? |
| **3.7 (Adv)** | Use `inspect.signature` to print parameter kinds (POSITIONAL_ONLY, etc.) of any function. |

---

## 4. Return Statements & Multiple Return Values
### 📝 Core Concepts
- `return` exits function; optional value
- No `return` → implicit `None`
- **Multiple returns**: Return tuple → unpack on call
- **Early returns**: Guard clauses for readability
- **Closures**: Return inner function (advanced)

### ❓ Practice Questions
| # | Question |
|---|----------|
| **4.1** | Write `min_max(lst)` returning `(min, max)`. Demonstrate unpacking. |
| **4.2** | What prints?<br>`def foo(): print("Inside"); result = foo(); print(result)` |
| **4.3** | Write `is_even(n)` with single `return` using boolean expression. |
| **4.4** | Write `get_user_info()` returning `{'name','age','email'}`. Show accessing values. |
| **4.5 (Adv)** | Write `create_multiplier(factor)` returning closure that multiplies input by `factor`. |
| **4.6 (Adv)** | Explain difference: `return None` vs `return` vs no return. Provide examples. |

---

## 5. Scope & Lifetime of Variables
### 📝 Core Concepts
- **LEGB Rule**: Local → Enclosing → Global → Built-in
- **`global`**: Modify module-level variable inside function
- **`nonlocal`**: Modify variable in enclosing (non-global) scope (Python 3+)
- **Mutable objects**: Reference passed → changes visible outside (no `global` needed for `.append()`)
- **Lifetime**: Garbage collected when no references remain

### ❓ Practice Questions
| # | Question |
|---|----------|
| **5.1** | Predict output & explain:<br>`x=10; def f(): x=5; print(x); f(); print(x)` |
| **5.2** | Modify above so `f()` changes global `x` to 20. Print after call. |
| **5.3** | Write nested function: outer has `count=0`, inner increments & returns `count` using `nonlocal`. Call inner 3x. |
| **5.4** | Why does this work without `global`?<br>`my_list=[1,2]; def f(item): my_list.append(item)` |
| **5.5 (Adv)** | Write `counter()` returning closure that increments & returns counter. Each `counter()` call creates independent counter. |
| **5.6 (Adv)** | Explain "late binding" in closures. Provide buggy example & fix. |

---

## 6. Docstrings & Function Documentation
### 📝 Core Concepts
- **PEP 257**: Docstring = first statement; triple-quoted
- **Styles**: Google (recommended), NumPy, reST
- **Access**: `help(func)`, `func.__doc__`
- **Tools**: Sphinx, pdoc, MkDocs
- **Minimal template**:
  ```python
  def func(param: type) -> type:
      """One-line summary.
      
      Args:
          param: Description.
      
      Returns:
          Description.
      
      Raises:
          ValueError: When...
      
      Examples:
          >>> func(1)
          2
      """
  ```

### ❓ Practice Questions
| # | Question |
|---|----------|
| **6.1** | Add Google-style docstring to:<br>`def calc_discount(price, disc_pct): return price * (1 - disc_pct/100)` |
| **6.2** | Write `validate_email(email)` with docstring specifying format & possible exceptions. |
| **6.3** | Use `help(len)`. What sections does it show? |
| **6.4 (Adv)** | Write docstring with doctest examples. Show command to run doctests. |
| **6.5 (Adv)** | Outline steps to generate HTML docs for a module using Sphinx. |

---

## 7. Type Hints & Annotations
### 📝 Core Concepts
- **PEP 484** (Python 3.5+), enhanced in 3.9+ (`list[int]`), 3.10+ (`|` for unions)
- **Syntax**: `def f(x: int) -> str:`
- **`typing` module**: `List`, `Dict`, `Optional`, `Union`, `Callable`, `TypeVar`
- **Runtime**: Stored in `__annotations__`; not enforced (use `mypy`, `pyright`)
- **Benefits**: IDE autocomplete, static analysis, self-documenting

### ❓ Practice Questions
| # | Question |
|---|----------|
| **7.1** | Add hints to `def greet(name): return f"Hello {name}"` |
| **7.2** | Annotate `process_data(data)` where `data` = `list[int] | None`, returns `bool` |
| **7.3** | Hint `apply_operation(x: float, op: callable) -> float` using `Callable` |
| **7.4** | Use `TypeVar` for generic `first_element(lst: list[T]) -> T` |
| **7.5 (Adv)** | Annotate function: input `dict[str, list[int]]`, output `list[tuple[str, int]]` |
| **7.6 (Adv)** | Explain `Optional[int]` vs `int | None`. When prefer one? |

---

## 8. Lambda (Anonymous) Functions
### 📝 Core Concepts
- **Syntax**: `lambda args: expression`
- **Limitations**: Single expression only (no statements, assignments)
- **Use cases**: Short callbacks for `sorted()`, `map()`, `filter()`, `apply()`
- **Avoid**: Complex logic → use `def` for readability

### ❓ Practice Questions
| # | Question |
|---|----------|
| **8.1** | Convert to lambda:<br>`def square(x): return x**2` |
| **8.2** | Sort `[(1,'b'), (3,'a'), (2,'c')]` by second element using `sorted(..., key=lambda...)` |
| **8.3** | Why SyntaxError?<br>`f = lambda x: if x>0: return x else: return -x` → Fix it. |
| **8.4** | Use `map` + lambda to convert `['1','2','3']` → `[1,2,3]` |
| **8.5 (Adv)** | Demonstrate late-binding closure bug with lambda in loop. Fix using default arg. |
| **8.6 (Adv)** | Compare `timeit` performance: lambda vs named function for `x*2`. When prefer which? |

---

## 9. Recursion
### 📝 Core Concepts
- **Base case**: Termination condition (⚠️ mandatory!)
- **Recursive case**: Reduces problem size
- **Call stack**: Depth limit ~1000 (`sys.getrecursionlimit()`)
- **Optimization**: `@lru_cache` (memoization), convert to iteration
- **Use cases**: Tree traversal, DFS, factorial, Fibonacci (with memoization)

### ❓ Practice Questions
| # | Question |
|---|----------|
| **9.1** | Write recursive `factorial(n)`. Assume `n >= 0`. |
| **9.2** | Implement `fibonacci(n)`. Optimize with `@lru_cache`. |
| **9.3** | Write recursive `reverse_string(s)`. |
| **9.4** | What happens if `factorial(-1)`? Add input validation. |
| **9.5 (Adv)** | Compute depth of nested list (e.g., `[1, [2, [3]]]` → 3). Handle empty lists. |
| **9.6 (Adv)** | Convert recursive `factorial` to iterative. Discuss pros/cons. |
| **9.7 (Adv)** | Implement recursive binary search on sorted list. Return index or `-1`. |

---

## 10. Higher-Order Functions & Decorators (Intro)
### 📝 Core Concepts
- **Higher-order function**: Takes/returns a function (`map`, `filter`, `sorted(key=...)`)
- **`functools`**: `partial`, `wraps`, `lru_cache`
- **Decorator syntax**: `@decorator` = syntactic sugar for `func = decorator(func)`
- **Essential**: Use `@wraps` to preserve metadata (`__name__`, docstring)
- **Common decorators**: `@staticmethod`, `@classmethod`, `@property`, custom logging/timing

### ❓ Practice Questions
| # | Question |
|---|----------|
| **10.1** | Convert Celsius `[0,10,20,30]` → Fahrenheit using `map` + lambda/named func. |
| **10.2** | Use `filter` + `is_prime` helper to get primes from `[2..10]`. |
| **10.3** | Write `@log_calls` decorator printing func name, args, return value. Apply to sample func. |
| **10.4** | Enhance `@log_calls` to measure execution time (`time.perf_counter`). |
| **10.5** | Write `@require_auth` decorator checking global `is_authenticated`; raise `PermissionError` if False. |
| **10.6 (Adv)** | Write parameterized `@repeat(n)` decorator calling func `n` times, returning results list. |
| **10.7 (Adv)** | Modify `@log_calls` to use `@wraps`. Show `help()` now shows original docstring. |

---

## 11. Common Mistakes & Best Practices
### 📝 Core Concepts
| Mistake | Fix |
|---------|-----|
| Mutable default (`items=[]`) | Use `items=None`; initialize inside |
| Unintended side effects | Return new objects; avoid modifying args |
| Overusing `*args/**kwargs` | Prefer explicit parameters for clarity |
| Ignoring return values | Assign or document intentional discard |
| Deeply nested logic | Extract helper functions |
| No error handling | Validate inputs; raise meaningful exceptions |
| Skipping docstrings/type hints | Adopt team standards; use linters |

**Best Practices Checklist**:
- ✅ Single responsibility (<20 lines ideal)
- ✅ Descriptive names (verbs for actions)
- ✅ Type hints + Google-style docstring
- ✅ Pure functions where possible (no side effects)
- ✅ Test edge cases (empty input, None, negatives)
- ✅ Lint with `flake8`, format with `black`
- ✅ Prefer vectorization over `.apply()` in Pandas

### ❓ Practice Questions
| # | Question |
|---|----------|
| **11.1** | Fix bug:<br>`def add_to_list(item, my_list=[]): my_list.append(item); return my_list` |
| **11.2** | Refactor 50-line `process_data()` into 4 helper functions (validate, clean, transform, save). |
| **11.3** | Write pure `calculate_total(prices: list[float], tax: float) -> float` (no mutation). |
| **11.4** | Why avoid `from math import *` inside function? Show naming conflict example. |
| **11.5 (Adv)** | Write pytest test for `divide(a,b)` raising `ZeroDivisionError` when `b=0`. |
| **11.6 (Adv)** | Run `mypy` on file with missing hints. Describe 2 errors and fixes. |

---

## 12. Use of Functions in Pandas
### 📝 Core Concepts
| Method | Use Case | Caution |
|--------|----------|---------|
| `.apply(func)` | Row/column-wise custom logic | Slower than vectorization; avoid for simple ops |
| `.map(dict_or_func)` | Series value substitution | Only for Series |
| `.transform(func)` | Group-wise transform (keeps shape) | Must return same length |
| `.agg(func)` | Aggregation (sum, mean, custom) | |
| `.pipe(func)` | Chain custom DataFrame functions | |
| **Vectorization** | `df['A'] * 2`, boolean indexing | ✅ **Always prefer** over `.apply()` when possible |
| **Numba** | JIT-compile numeric `.apply()` funcs | For CPU-bound loops |

### ❓ Practice Questions
| # | Question |
|---|----------|
| **12.1** | `s = pd.Series(['apple','banana'])`. Use `.apply(lambda x: len(x))` to get lengths. |
| **12.2** | Map `pd.Series(['M','F','M'])` → `['Male','Female','Male']` using `.map(dict)`. |
| **12.3** | DataFrame with 'A','B'. Use `.apply(axis=1)` to create 'sum' column (row-wise sum). |
| **12.4** | Write `clean_text(text)` (lower + strip). Apply to `df['comments']` column. |
| **12.5** | Group by 'category', compute coefficient of variation (`std/mean`) per group using `.apply()`. |
| **12.6 (Adv)** | Compare `%timeit` for `s.apply(lambda x: x**2)` vs `s**2` on 1M-element Series. Discuss. |
| **12.7 (Adv)** | Write `remove_outliers_iqr(df, col)` using IQR method. Apply via `.pipe()`. |
| **12.8 (Adv)** | Skeleton: Use `@numba.jit` to accelerate numeric function applied via `.apply()`. |

---

## 📎 Appendix: Answer Key (Concise Solutions)
*💡 Solutions are minimal; adapt to your environment.*

### Section 1
- **A1.1**  
  ```python
  def add_numbers(a, b): return a + b
  print(add_numbers(5, 3))  # 8
  ```
- **A1.2**  
  ```python
  def print_greeting(name):
      print(f"Hello, {name}!")
      print("Welcome to the program.")
  ```
- **A1.4** Function: standalone. Method: defined inside class, first param `self`.
- **A1.5**  
  ```python
  def describe_function(func):
      print(f"Name: {func.__name__}\nDoc: {func.__doc__}")
  ```

### Section 2
- **A2.1**  
  ```python
  def second_place_winner(name, score=0):
      print(f"{name} scored {score}")
  ```
- **A2.4** No hard limit, but ≤20-30 lines recommended for readability/maintainability.

### Section 3
- **A3.4** Bug: mutable default shared across calls. Fix:  
  ```python
  def add_item(item, items=None):
      if items is None: items = []
      items.append(item)
      return items
  ```
- **A3.6**  
  ```python
  def safe_divide(x, y, /, *, precision=2):
      return round(x / y, precision)
  safe_divide(10, 3, precision=3)  # OK
  safe_divide(x=10, y=3)  # TypeError: positional-only
  ```

### Section 4
- **A4.2** Prints `"Inside"` then `None` (no return → implicit None).
- **A4.5**  
  ```python
  def create_multiplier(factor):
      return lambda x: x * factor
  double = create_multiplier(2); double(5)  # 10
  ```

### Section 5
- **A5.1** Prints `5` then `10` (local `x` shadows global).
- **A5.3**  
  ```python
  def outer():
      count = 0
      def inner():
          nonlocal count
          count += 1
          return count
      return inner
  counter = outer(); counter(), counter()  # (1, 2)
  ```
- **A5.6** Late binding: loop creates lambdas referencing same variable. Fix: `lambda i=i: i`.

### Section 6
- **A6.1**  
  ```python
  def calculate_discount(price: float, discount_percent: float) -> float:
      """Calculate discounted price.
      
      Args:
          price: Original price (positive float).
          discount_percent: Discount percentage (0-100).
      
      Returns:
          Discounted price.
      """
      return price * (1 - discount_percent / 100)
  ```

### Section 7
- **A7.2**  
  ```python
  from typing import Optional
  def process_data(data: Optional[list[int]]) -> bool: ...
  # Python 3.10+: data: list[int] | None
  ```
- **A7.4**  
  ```python
  from typing import TypeVar
  T = TypeVar('T')
  def first_element(lst: list[T]) -> T:
      return lst[0]
  ```

### Section 8
- **A8.3** Lambda can’t contain statements. Fix: `lambda x: x if x>0 else -x`
- **A8.5** Bug:  
  ```python
  funcs = [lambda: i for i in range(3)]  # All return 2
  # Fix:
  funcs = [lambda i=i: i for i in range(3)]
  ```

### Section 9
- **A9.1**  
  ```python
  def factorial(n):
      if n <= 1: return 1
      return n * factorial(n-1)
  ```
- **A9.5**  
  ```python
  def list_depth(lst):
      if not isinstance(lst, list): return 0
      if not lst: return 1
      return 1 + max(list_depth(item) for item in lst)
  ```

### Section 10
- **A10.3**  
  ```python
  from functools import wraps
  def log_calls(func):
      @wraps(func)
      def wrapper(*args, **kwargs):
          print(f"Calling {func.__name__} with {args}, {kwargs}")
          result = func(*args, **kwargs)
          print(f"Returned {result}")
          return result
      return wrapper
  ```
- **A10.6**  
  ```python
  def repeat(n):
      def decorator(func):
          @wraps(func)
          def wrapper(*args, **kwargs):
              return [func(*args, **kwargs) for _ in range(n)]
          return wrapper
      return decorator
  ```

### Section 11
- **A11.1** Same fix as A3.4 (use `items=None`).
- **A11.5**  
  ```python
  # test_divide.py
  import pytest
  def test_divide_zero(): 
      with pytest.raises(ZeroDivisionError):
          divide(1, 0)
  ```

### Section 12
- **A12.3**  
  ```python
  df['sum'] = df.apply(lambda row: row['A'] + row['B'], axis=1)
  # Better: df['sum'] = df['A'] + df['B']
  ```
- **A12.6** Vectorized (`s**2`) is 10-100x faster than `.apply(lambda x: x**2)`.
- **A12.7**  
  ```python
  def remove_outliers_iqr(df, col):
      Q1 = df[col].quantile(0.25); Q3 = df[col].quantile(0.75)
      IQR = Q3 - Q1
      return df[~((df[col] < (Q1 - 1.5*IQR)) | (df[col] > (Q3 + 1.5*IQR)))]
  df_clean = df.pipe(remove_outliers_iqr, 'value')
  ```

---

✅ **How to Use This Guide**  
1. Study notes → attempt questions without looking at answers  
2. Check solutions; refactor for clarity/performance  
3. For advanced topics: implement in real projects (e.g., decorators for logging, Pandas optimizations)  
4. Run static checks: `mypy file.py`, `flake8 file.py`  
5. Contribute improvements!  

*Document version: 2026.01.28 | Compiled with ❤️ for Python learners*  
*Always verify behavior in your specific Python/Pandas environment.*
