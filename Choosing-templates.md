You can set a template globally at the `config/mailtemplate.php`

```php
<?php

return [
    'template' => 'default',
    ...
];
```

And you can extend all mail views with default template as like below.

```php
@extends("mailtemplate::emails.{$template}")
```

Or if you want you can extend some mail views with the nondefault template as like below.

```php
@extends("mailtemplate::emails.blitz")
```

Look at the templates;

1. Default

![](https://image.ibb.co/nGm7zv/default.png)

2. Blitz

![](https://preview.ibb.co/eOmUCF/blitz.jpg)

3. Campaign

![](https://preview.ibb.co/h6MJ6a/campaign.png)