**How to begin**

The ideal way to start using this package is to download a ready-made project for it.

https://github.com/drago-ex/simple-project

**Basic traits**
- Drago\Simple\Base\Sessions
- Drago\Simple\Base\Responses
- Drago\Simple\Base\Messages

**Sessions**
```php
use Drago\Simple\Base\Sessions;

// Get session class.
$this->session();
```

**Messages**
```php
use Drago\Simple\Base\Messages;

// Save message to session.
$this->flashMessage('Save message.');

// Get message from sessions.
$this->getFlashMessage();
```

**Responses**
```php
use Drago\Simple\Base\Responses;

$this->redirect('#');
```

**Template engine**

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

**Project configuration**

Complete project settings can be found in [Bootstrap.php](https://github.com/drago-ex/simple-project/blob/master/app/Bootstrap.php) and [index.php](https://github.com/drago-ex/simple-project/blob/master/index.php)

**Documentation**
- https://github.com/nette/latte
- https://github.com/nette/http
- https://github.com/nette/tracy
- https://github.com/nette/robot-loader
