**How to begin**

The ideal way to start using this package is to download a ready-made project for it.

https://github.com/drago-ex/simple-project

**Basic traits**
- Drago\Simple\Base\Forms
- Drago\Simple\Base\Sessions
- Drago\Simple\Base\Responses
- Drago\Simple\Base\Requests

**Components**

- Drago\Simple\Component\Messages
```php
use Drago\Simple\Component\Messages;

// Save message to session.
$this->flashMessage('Save message.');

// Get message from sessions.
$this->getFlashMessage();
```

- Drago\Simple\Redirect
```php
use Drago\Simple\Component\Redirect;

$this->redirect('#');
```

**Latte template engine**
- Drago\Simple\Latte

The Latte class we pass through construct.
```php
final class Home
{
	/** @var Latte\Engine */
	private  $latte;


	public function __construct(Latte\Engine $latte)
	{
		$this->latte = $latte;
	}
}
```

**Tempalte variables**

Path to root for img,css,js etc:
```html
{$basePath}
```

Print the message in the template:
```html
<p n:if="$message">{$message}</p>
```

**How to use translator**
```
composer require drago-ex/translator
```

We'll call the trait to detect the language:

```php
use Drago\Simple\Base\Requests;
```

Add a field of languages:
```php
/** @var array */
private $lang = ['en', 'cs'];
```

Add this code to the constructor:

```php
$locale = $this->httpRequest()->detectLanguage($this->lang);
$this->translator = new Translator(__DIR__ . '/locale/' . $locale . '.ini');
```

A language translation is expected:
```
/locale/en.ini 
``` 

```
/locale/cs.ini
```

Latte filter registration:

```php
$translator = $this->translator;
$this->latte->addFilter('translate', function ($message) use ($translator) {
	return $translator->translate($message);
});
```

**Project configuration**

Complete project settings can be found in [Bootstrap.php](https://github.com/drago-ex/simple-project/blob/master/app/Bootstrap.php) and [index.php](https://github.com/drago-ex/simple-project/blob/master/index.php)

**Documentation**
- https://github.com/nette/forms
- https://github.com/nette/http
- https://github.com/nette/tracy
- https://github.com/nette/robot-loader