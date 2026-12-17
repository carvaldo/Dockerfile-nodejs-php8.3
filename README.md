# Dockerfile Node.js + PHP 8.4

Imagem Docker baseada em `php:8.4-cli` para desenvolvimento web, com Node.js LTS, Composer e extensões PHP comuns para projetos modernos.

O repositório/imagem no Docker Hub permanece `carvaldo/node-php8.3` por compatibilidade com stacks existentes (ex.: Lxtec-Stack).

## O que esta imagem inclui

- PHP 8.4 (CLI)
- Node.js LTS (via NodeSource)
- Composer
- Locale `pt_BR.UTF-8`
- Utilitários de sistema (`curl`, `wget`, `zip`, `unzip`, `nano`, `ping`, `poppler-utils`, `libtiff-tools` — inclui `tiffinfo`)
- Python 3 com `numpy`, `PIL` e `scipy` (`python3`, `python3-numpy`, `python3-pil`, `python3-scipy`)
- Tesseract OCR com idioma português (`tesseract-ocr`, `tesseract-ocr-por`)
- Chrome for Testing e ChromeDriver no mesmo milestone (`156.0.8078.80`). Binários em `/opt/chrome/chrome` e `/usr/bin/chromedriver`, com symlinks `chromium` / `google-chrome`. Não use o `chromedriver` empacotado pelo Laravel Dusk em `vendor/`: a versão diverge e a sessão do browser não abre.
- OpenJDK 21 (JRE headless) e veraPDF CLI (`/opt/verapdf`, comando `verapdf`) para validação PDF/A e PDF/UA
- Extensões PHP:
  - `pdo`, `pdo_mysql`, `pgsql`, `pdo_pgsql`
  - `mbstring`, `exif`, `pcntl`, `bcmath`
  - `gd`, `zip`, `intl`, `calendar`, `sqlite3`
  - `imagick` (via PECL)

## Build da imagem

No diretório deste projeto, execute:

```bash
docker build -t carvaldo/node-php8.3 .
```

## Versionamento de tags

Padrão sugerido de versão para publicação:

- `carvaldo/node-php8.3:latest`
- `carvaldo/node-php8.3:1.6.x`

## Executar o container

Exemplo de execução com o volume do projeto local:

```bash
docker run --rm -it \
  -p 8000:8000 \
  -v "$PWD":/var/www/html \
  -w /var/www/html \
  carvaldo/node-php8.3 bash
```

## Verificações rápidas

Depois de iniciar o container:

```bash
php -v
node -v
npm -v
composer -V
php -m | rg "imagick|pdo|mbstring|gd|intl"
chromium --version
chromedriver --version
verapdf --version
python3 --version
tesseract --version
pdftoppm -v
tiffinfo
```

## Observações

- Diretório de trabalho padrão: `/var/www/html`
- Porta exposta no Dockerfile: `8000`
