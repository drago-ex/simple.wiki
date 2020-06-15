**How to begin**

The ideal way to start using this package is to download a ready-made project for it.

https://github.com/drago-ex/simple-project

**Basic traits**
- Drago\Simple\Base\Session
- Drago\Simple\Base\Response
- Drago\Simple\Base\Message

**Session**
```php
use Drago\Simple\Base\Session;

// Get session class.
$this->session();
```

**Message**
```php
use Drago\Simple\Base\Message;

// Save message to session.
$this->flashMessage('Save message.');

// Get message from sessions.
$this->getFlashMessage();
```

**Response**
```php
use Drago\Simple\Base\Response;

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
