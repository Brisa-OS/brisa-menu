# Brisa Menu

Menu iniciar por categorias, feito para toque.

Faz parte do **[Brisa OS](https://github.com/themaxalan-dot/brisa-os)**, sistema Linux leve e feito para toque para o
tablet Ainol Novo 7 (Allwinner A13). O desenvolvimento acontece no `brisa-os`; este repositório é uma cópia
sincronizada a cada publicação, para quem quer estudar ou reaproveitar só este programa.

## Conteúdo

- `src/`: código-fonte (C + cairo + Xlib, usando a biblioteca comum [brisa-base](https://github.com/themaxalan-dot/brisa-base));
- `Config.in` e `*.mk`: pacote do Buildroot (BR2_EXTERNAL do `brisa-os`);
- `raiz/` (quando existe): scripts que vão para o sistema com o mesmo caminho (ex.: `raiz/usr/bin/...`).

## Compilar

Dentro do `brisa-os`, o programa é compilado pelo `scripts/03-build-linux.sh`. Fora dele, num Linux com X11:

```bash
gcc -O2 -I<caminho do brisa-base> src/*.c $(pkg-config --cflags --libs cairo x11) -lm
```

## Licença

GPL-3.0.
