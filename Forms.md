**If we need forms, we can use this package**
```
composer require nette/forms
```

Then add a latte filter.
```php
$latte->onCompile[] = function () use ($latte) {
	FormMacros::install($latte->getCompiler());
};
```

**Documentation**
- https://github.com/nette/forms
