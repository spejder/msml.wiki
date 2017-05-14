Der er et antal forskellige måder at installere MSML på. Nogle kræver en fungerende PHP-installation og andre et fungerende Docker-setup.

## composer
MSML findes som pakke på [Packagist.org](https://packagist.org/packages/spejder/msml) og kan installeres som composer-pakke med enten
```
$ composer require spejder/msml
$ ./vendor/bin/msml
```
eller
```
$ composer global require spejder/msml 
$ ~/.composer/vendor/bin/msml
```

## phar-fil
MSML kan også downloades pakket som en phar-fil fra [GitHub](https://github.com/spejder/msml/releases/latest).
```
$ curl -sSL https://github.com/spejder/msml/releases/download/0.1.0-beta3/msml.phar > ~/bin/msml
$ chmod +x ~/bin/msml
$ msml
```

## Docker-image
MSML findes envidere som et Docker-image (med MLMMJ) på [Docker Hub](https://hub.docker.com/r/spejder/msml/):
```
$ docker pull spejder/msml
$ docker run --rm -it -v $(pwd):/workdir -v /var/spool/mlmmj:/var/spool/mlmmj spejder/msml
```

### Whalebrew
MSML kan også installeres via [Whalebrew](https://github.com/bfirsh/whalebrew):
```
$ whalebrew install spejder/msml
$ msml
```
