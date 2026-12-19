# 🍊 Tangerine

Player de música **construído em cima do [Strawberry Music Player](https://github.com/strawberrymusicplayer/strawberry)**, criado por Jonas Kvinge e colaboradores (que, por sua vez, nasceu do Clementine).

Todo o mérito do som, da biblioteca e das tags é deles. A Tangerine muda o nome e a aparência:

- tema preto, cinza escuro e laranja;
- ícones de linha, sem morangos;
- barra lateral, progresso e volume redesenhados;
- colunas e lista de artistas mais limpas.

Este não é um projeto oficial do Strawberry. Problemas da Tangerine não devem ser reportados a eles.
Se gostar, [patrocine o Strawberry](https://github.com/sponsors/jonaski).

## Compilar no Fedora

```bash
sudo dnf builddep strawberry
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DENABLE_LAYERSHELLQT=OFF
cmake --build build -j8
./build/strawberry
```

## Licença

GPL v3, como o Strawberry (ver [COPYING](COPYING)).
Os ícones de linha derivam do [Adwaita Icon Theme](https://gitlab.gnome.org/GNOME/adwaita-icon-theme) do GNOME (LGPL v3 ou CC BY-SA 3.0).
