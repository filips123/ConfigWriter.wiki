## Installation

### Requirements

PHP Config Writer requires *[PHP][link-php] 5.5.9* or higher.
Also, the config directory needs to be writable by web server in order to save config file.

### Using Composer

The reccomended way to install ConfigWriter is with [Composer][link-composer], dependency manager for PHP.

You should just require `filips123/config-writer` in your project.

```bash
composer require filips123/config-writer:^2.0
```

You would only need to include autoloader and namespace in your script.

```php
<?php

use ConfigWriter\Config;

require 'vendor/autoload.php';

$config = new Config;
```

### Manually Installation

Alternatively, you could download files from GitHub and then manually include them in your script.

You whould need to include all files and namespace in your script.

```php
<?php

use ConfigWriter\Config;

require 'src/Exceptions/UnsupportedFormatException.php';
require 'src/Exceptions/WriteException.php';
require 'src/ConfigInterface.php';
require 'src/AbstractConfig.php';
require 'src/Config.php';
require 'src/Record.php';
require 'src/Writers/WriterInterface.php';
require 'src/Writers/PhpWriter.php';

$config = new Config;
```

[link-php]: https://php.net/
[link-composer]: https://getcomposer.org/
