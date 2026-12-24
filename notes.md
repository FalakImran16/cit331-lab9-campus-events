# Lab 9 notes
 
## Task 1: arrays
1. What does unset() leave behind in the keys of an indexed array? ...
A gap (missing key) — unset() removes the element without reindexing or renumbering the remaining keys.
2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list? ...
array_filter() preserves the original keys by default. Wrap it in array_values(...) to get a fresh 0, 1, 2... indexed list.
3. What is the PHP equivalent of JavaScript's map, filter and reduce? ...
array_map(), array_filter(), and array_reduce().
4. What does usort need as its second argument, and what does <=> return? ...
A comparison callback function. The spaceship operator (<=>) returns -1 (less than), 0 (equal), or 1 (greater than).
5. Why is an array of records the same shape as JSON? ...
A JSON array of objects maps directly to an indexed array of associative arrays in PHP when decoded with json_decode($json, true).
 
## Task 2: storage
1. What does LOCK_EX do and why does a web application need it?
   - `LOCK_EX` places an exclusive write lock on the file during `file_put_contents()`, so only one process writes at a time and concurrent requests do not corrupt the file.
2. What does loadEvents return when the file is damaged? Why not let the error show?
   - It returns an empty array `[]` (safe fallback). Showing raw errors leaks file paths, structure, and internals to visitors, and can break the page layout.
3. Why is the data folder blocked with .htaccess?
   - To prevent visitors from directly downloading or viewing `data/events.json` over HTTP (`Require all denied` returns 403 Forbidden), while PHP can still read it from disk.
4. What did the test page print for each row?
   - The event details for each record from `events.json` (such as ID, title, category, date, and place/venue, depending on how `storage_test.php` formats output).
5. What would happen to the data if two visitors saved at the same instant without a lock?
   - A race condition: one write can overwrite the other (lost update), or interleaved writes can leave truncated/invalid JSON.
## Task 3: list
| Address | Events shown |
| category=Workshop | 2 |
| when=upcoming | 4 |
| when=past | 2 |
| q=lab | 3 |
| category=Talk&when=past | 0 |

- `category=<script>`: Ignored because it is not in `CATEGORIES` (whitelist), so all events / default filter behavior stays intact.
- `msg=added`: Shows the flash message; `msg=<b>hi</b>`: Shows no message because it is not in `$messages`.
- Step 3.3 (XSS / printing `$_GET["msg"]` directly): If the code echoed `$_GET["msg"]` directly without a whitelist or escaping, an attacker could inject HTML/JavaScript (e.g., `<script>alert(1)</script>` or event handlers), causing Reflected XSS — running arbitrary scripts in a visitor's browser, stealing session/data, or defacing the page.

1. What does `use ($category, $when, $q, $today)` do in the filter function?
   - It imports those outer variables into the anonymous closure's scope so `array_filter()` can read the active filters and today's date inside the callback.
2. Why is the date compared as a string ("2027-01-12" < "2027-02-01") and why does this work?
   - Because ISO-8601 dates (`YYYY-MM-DD`) are zero-padded and ordered from most-significant unit to least-significant (year, then month, then day), so lexicographical string comparison matches chronological order.
3. Why are the flash messages looked up in an array instead of printed?
   - To enforce a strict allowlist of safe, pre-approved messages and block arbitrary user input or injected markup/XSS payloads.
4. Which array functions calculate the statistics?
   - Typically `array_filter()` (for counting matching subsets like upcoming/past/category), `array_count_values()` or `array_reduce()` (for per-category/summary counts), and `count()` for totals.
   
   ## Task 4: add
1. What is Post-Redirect-Get and which problem does it solve?
   - A pattern where a successful `POST` responds with a redirect (`Location`) to a `GET` page (`events.php`). It solves duplicate submissions on refresh (`F5`) and avoids the browser's form-resubmission warning.
2. Which function validated the seats? What does it return for "ten"?
   - `filter_var()` (with `FILTER_VALIDATE_INT` and range bounds, or `ctype_digit()` depending on your implementation). For `"ten"`, `filter_var("ten", FILTER_VALIDATE_INT)` returns `false`.
3. How is the date validated (two checks)?
   - Format/calendar validity check (e.g., `YYYY-MM-DD` / `DateTime` / `checkdate`) and a future/today check so past dates are rejected.
4. What was the message when I changed the category value in DevTools?
   - The category validation error message (e.g., asking to choose a valid category from the allowed list), because `in_array($old["category"], CATEGORIES, true)` enforces strict matching against the allowlist and blocks `"Hacking"`.
5. Where should text be escaped: when it is saved or when it is printed? Why?
   - When it is printed (output escaping with `htmlspecialchars()`). Storing raw text keeps data honest and avoids double-encoding across JSON, exports, or different contexts.

   ## Task 5: delete and export

| Address | Status | What the page shows |
| :--- | :--- | :--- |
| events.php | 200 | Events list page with stats cards, filters, and Delete buttons |
| delete.php (typed in the address bar) | 302 / 303 (→ 200) or 405 | Rejects non-POST access and redirects to events.php (or returns Method Not Allowed) |
| nonexistent.php | 404 | Apache "Not Found" error page |
| data/events.json | 200 (or 403/404) | Raw JSON array of stored events (unless restricted by server rules) |
| export.php | 200 | Triggers download of events-YYYY-MM-DD.csv with all event rows |

1. Why must delete use POST?
   - Destructive actions should not happen on GET requests because browsers, prefetching, crawlers, or accidental link clicks can trigger them. POST (with confirmation and PRG redirect) prevents accidental deletions and duplicate submissions on refresh.
2. What do the two headers in export.php do?
   - `Content-Type` (e.g., `text/csv; charset=utf-8`) tells the browser the response is CSV text with UTF-8 encoding, and `Content-Disposition: attachment; filename="..."` forces a file download instead of rendering it inline.
3. Why does delete.php use basename() before unlink()?
   - `basename()` strips any directory or traversal segments (like `../`), preventing path traversal attacks so `unlink()` can only delete a file inside the intended uploads directory.
4. What does fputcsv do for a value that contains a comma?
   - It wraps the field in double quotes (`"..."`) and escapes any internal double quotes (e.g., `""`), keeping commas and quotes inside a single CSV cell.

   ## Task 6: upload

| Test | Result |
| :--- | :--- |
| Normal PNG | Accepted; saved with a random hex filename in `uploads/` and shown as a thumbnail on `events.php` |
| File over 1 MB | Rejected with size error message; event not saved |
| fake.jpg (really text) | Rejected with real-image error message; event not saved |
| shell.png (really PHP) | Rejected with real-image error message; event not saved |

1. Why is the real type checked with finfo and not with the file name or the browser's type?
   - Both the file name (extension) and the browser-supplied MIME type (`$_FILES["poster"]["type"]`) come from the client and can be easily spoofed. `finfo` inspects the actual file contents (magic bytes) on the server, paired with `getimagesize()` to verify it is a genuine image.
2. Why does the file get a random name?
   - Generating a random name (such as `bin2hex(random_bytes(8))` plus the validated extension) prevents path traversal attacks (like `../../`), avoids overwriting existing files, and hides original client filenames.
3. What does .htaccess in uploads protect against?
   - It prevents Apache from executing scripts (such as PHP or CGI) inside `uploads/` and can restrict direct access/indexing so uploaded files stay passive data rather than runnable code.
4. Which PHP settings limit upload size?
   - `upload_max_filesize` (max size of a single uploaded file), `post_max_size` (max total size of the POST request body, which must be at least as large as `upload_max_filesize`), and `memory_limit` (if scripts/image processing buffer the file in memory).

   ## Task 7: attack table
| # | What I did | What happened | Code that stopped it |
| --- | --- | --- | --- |
| 1 | Added an event with title `<img src=x onerror=alert(1)>` in `add.php` and viewed `events.php` | Shown as plain text; no alert popup ran | Output escaping via `e()` (`htmlspecialchars()`) when rendering event titles |
| 2 | Opened `events.php?q=<script>alert(1)</script>` | Shown as literal text inside the search input; no script executed | Output escaping via `e()` on the search query value |
| 3 | Opened `delete.php` directly in the browser address bar (GET) | Returned `405 Method Not Allowed`; `events.json` and `uploads/` unchanged | POST-only method guard in `delete.php` |
| 4 | Changed hidden `id` to `abc` in DevTools on the delete form and submitted POST | Redirected with "does not exist" message; no data deleted | Integer/existence validation before deleting from `events.json` |
| 5 | Uploaded a 2 MB image through `add.php` | Rejected with size error message; nothing saved | File size check (`> 1_000_000` bytes) in `add.php` |
| 6 | Uploaded a text file renamed to `.png` via `add.php` | Rejected with real-image error message; nothing saved | Server-side `finfo` MIME check + `getimagesize()` + random hex naming |
| 7 | Requested `data/events.json` and `uploads/` directly in the browser | Blocked with `403` / refused directory listing | `.htaccess` rules in `data/` and `uploads/` |
| 8 | Opened `api/events.php?id=1%20OR%201=1` | Returned `404` JSON error; no SQL/data leak | Strict integer `id` parsing/validation in `api/events.php` |

Something I would still improve (hint: CSRF tokens for forms, login for the admin pages, a real database): Add per-session CSRF tokens on POST forms (including `delete.php`), put admin/write actions behind authentication, and move from `events.json` to a parameterized relational database.