**If you want to use translation, we can use this package**
```
composer require drago-ex/translator
```

Set the language array:

```php
/** @var array */
private $lang = ['en', 'cs'];
```

Add this code to the constructor:

```php
$locale = (new Request)->detectLanguage($this->lang);
$translator = new Translator(__DIR__ . '/locale/' . $locale . '.ini');
```

Then add a latte filter.
```php
$this->latte->addFilter('translate', function ($message) use ($translator) {
	return $translator->translate($message);
});
```

**Documentation**
- https://github.com/drago-ex/translator
