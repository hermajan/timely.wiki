<i id="wiki-icon">🕐</i>
<p id="wiki-perex">Current time formatting in PHP: namespace <code>Timely\Times</code>.</p>

## [Helper](https://github.com/hermajan/time/blob/master/src/timely/times/Helper.php)
PHP class `Timely\Times\Helper` with basic time and date formatting:
- `date()`: Instance method returning the current date in `d.m.Y` format.
- `format()`: Static method returning the current time in `H:i:s` format.

```php
use Timely\Times\Helper;

Helper::format(); // "14:05:09"
(new Helper())->date(); // "19.10.2026"
```

This namespace is PHP only and has no browser demo. For clocks in the browser see [Clocks](Clocks.md).
