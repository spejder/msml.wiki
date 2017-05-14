Der er et antal forskellige måder at installere MSML på. Nogle kræver en fungerende PHP-installation og andre et fungerende Docker-setup.

## composer
MSML findes som pakke på [Packagist.org](https://packagist.org/packages/spejder/msml) og kan installeres som composer-pakke med enten
```
$ composer require spejder/msml 
```
eller
```
$ composer global require spejder/msml 
```
## phar-fil
MSML kan også downloades pakket som en phar-fil fra [GitHub](https://github.com/spejder/msml/releases/latest).

## Docker-image
MSML findes envidere som et Docker-image (med MLMMJ) på [Docker Hub](https://hub.docker.com/r/spejder/msml/):
```
$ docker pull spejder/msml
```
### Whalebrew
MSML kan også installeres via [Whalebrew](https://github.com/bfirsh/whalebrew):
```
$ whalebrew install spejder/msml
```
