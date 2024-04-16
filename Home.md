- [System Design](https://github.com/karanpratapsingh/system-design/blob/main/README.md)
- [Laravel Tip](https://github.com/LaravelDaily/laravel-tips/blob/master/factories.md)

### PHP
- https://github.com/piotrplenik/clean-code-php#use-the-same-vocabulary-for-the-same-type-of-variable
- https://github.com/alexeymezenin/laravel-best-practices
- https://rikkeisoft.github.io/sonar-rules/php.html
- https://laravel.com/api/6.x/Illuminate/Foundation/Testing/Concerns/MakesHttpRequests.html
- Kiểm tra nâng cấp php version
	+ https://www.sitepoint.com/quick-intro-phpcompatibility-standard-for-phpcs-are-you-php7-ready/
	+ Step:
		- composer require "squizlabs/php_codesniffer=3.*"
		- composer require phpcsstandards/phpcsutils:"^1.0"
		- cd /vendor/squizlabs/php_codesniffer/CodeSniffer/Standards => git clone https://github.com/PHPCompatibility/PHPCompatibility.git
	+ cmd run: ./vendor/bin/phpcs --standard=PHPCompatibility --extensions=php --runtime-set testVersion 8.0 <path> --report-full=<path>.txt

### JAVASCRIPT
- https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Selectors/Combinators
- https://developer.mozilla.org/en-US/docs/Web/API/Element/classList
- https://dom.spec.whatwg.org/

### MYSQL
- https://dev.mysql.com/doc/refman/5.7/en/json-function-reference.html