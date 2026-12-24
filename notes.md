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
## Task 3: list and filters

| URL | Events shown / Result |
| --- | --- |
| `events.php?category=Workshop` | (count likho, e.g. 2) |
| `events.php?when=upcoming` | (count likho) |
| `events.php?when=past` | (count likho) |
| `events.php?q=lab` | (count likho) |
| `events.php?category=Talk&when=past` | 0 (none) |
| `events.php?category=<script>` | (all events, ignored because not in whitelist) |
| `events.php?msg=added` | Flash message shown |
| `events.php?msg=<b>hi</b>` | No message shown |