## How to begin
The ideal way to start using this package is to download a ready-made project for it.

https://github.com/drago-ex/simple-project

## Basic
- Forms | [Documentation](https://github.com/nette/forms)

```php
use Drago\Simple\Base\Forms;

$form = $this->forms();
````

- Sessions | [Documentation](https://github.com/nette/http)
```php
use Drago\Simple\Base\Sessions;

$this->session();
````
- Response | [Documentation](https://github.com/nette/http)

```php
use Drago\Simple\Base\Responses;

$this->response();
````

## Components

- Messages
```php
use Drago\Simple\Component\Messages;

$this->flashMessage('Save message.');
$this->getFlashMessage();
```

- Redirect
```php
$this->redirect('#');
```

## Latte template engine
- Latte | [Documentation](https://github.com/nette/latte)

The Latte class we pass through construct, then follow the documentation.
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

Complete demonstration of use:
```php
<?php

namespace App;

use Drago\Simple\Base\Forms;
use Drago\Simple\Component\Messages;
use Drago\Simple\Component\Redirect;
use Latte\Engine;
use Nette\Forms\Form;


final class Home
{
	use Forms;
	use Messages;
	use Redirect;

	/** @var Engine */
	private  $latte;


	public function __construct(Engine $latte)
	{
		$this->latte = $latte;
	}


	protected function contact(): Form
	{
		$form = $this->forms();
		$form->addText('email', 'E-mail')
			->setRequired();

		$form->addText('subject', 'Subject')
			->setRequired();

		$form->addTextArea('content', 'Content')
			->setRequired();

		$form->addSubmit('send', 'Send');
		if ($form->isSuccess()) {
			$this->flashMessage('The message was sent successfully.');
			$this->redirect('#');
		}
		return $form;
	}


	public function render(): void
	{
		$parameters = [
			'message' => $this->getFlashMessage(),
			'contact' => $this->contact(),
		];
		$this->latte->render(__DIR__ . '/templates/Home.latte', $parameters);
	}
}

```

Latte template:
```html
<p n:if="$message">{$message}</p>

{* path to root project *}
{$basePath}

{* form *}
{$contact}
```

## Project configuration
Complete project settings can be found in [Bootstrap.php](https://github.com/drago-ex/simple-project/blob/master/app/Bootstrap.php) and [index.php](https://github.com/drago-ex/simple-project/blob/master/index.php)

Documentation
- https://github.com/nette/tracy
- https://github.com/nette/robot-loader