# README - OBS Studio 30.0.2 com NVENC no Arch Linux + NVIDIA 470xx

## Objetivo

Este documento registra, em linguagem simples, como foi feito o ajuste para deixar o `OBS Studio 30.0.2` funcionando em um `Arch Linux` moderno com driver `NVIDIA 470xx`, incluindo o encoder `NVENC`.

A ideia principal foi:

- manter o sistema atual do Arch sem fazer downgrade global de bibliotecas;
- usar o `OBS 30.0.2` porque ele e a ultima linha que faz sentido para o cenario do driver `470xx`;
- criar uma camada de compatibilidade local, so para este usuario;
- reativar o `NVENC` com uma versao de headers compativel com o driver.

---

## Resumo rapido para leigos

O problema nao era apenas "instalar uma versao antiga do OBS".

No Arch Linux rolling, os pacotes do sistema continuam andando para frente. Entao, quando o `OBS 30.0.2` foi instalado, ele tentou abrir usando bibliotecas antigas que ja nao existiam mais no sistema atual.

Em termos simples:

- o `OBS` antigo precisava de "pecas" antigas;
- o sistema atual ja tinha "pecas" novas;
- trocar tudo para pecas antigas quebraria outros programas;
- entao a solucao foi montar um "kit de pecas antigas" separado, dentro da pasta do usuario, e fazer o `OBS` usar esse kit so quando ele for aberto.

Depois disso, o `NVENC` ainda nao apareceu de primeira, porque o driver `470xx` suporta uma API mais antiga da NVIDIA. Foi preciso recompilar um `ffmpeg 6` local com o conjunto certo de headers NVIDIA para bater com o driver.

---

## Ambiente usado

Data do procedimento:

- `2026-03-29`

Sistema operacional:

- `Arch Linux`
- modelo de atualizacao: `rolling release`

Versoes observadas durante o procedimento:

- Kernel: `Linux 6.19.10-arch1-1`
- Desktop: `KDE`
- Sessao grafica: `X11`
- GPU: `NVIDIA GeForce GTX 660`
- Driver NVIDIA: `470.256.02`
- Python do sistema: `3.14.3`
- `ffmpeg` do sistema: `8.1-3`
- `x264` do sistema: `0.165`
- `mbedtls` do sistema: `3.6.5-1`
- `libdatachannel` do sistema: `0.24.1-1`

Estado inicial do OBS:

- pacote instalado antes da troca: `obs-studio-git 32.1.0.r1.gb8ab531-1`
- pacote desejado: `obs-studio 30.0.2-4`

Pacote do OBS antigo encontrado em cache local:

- `/var/cache/pacman/pkg/obs-studio-30.0.2-4-x86_64.pkg.tar.zst`

---

## Problema encontrado

Depois do downgrade para `OBS 30.0.2`, o binario nao abria.

O primeiro erro foi:

```text
obs: error while loading shared libraries: libavcodec.so.60: cannot open shared object file: No such file or directory
```

Isso mostrou que o `OBS 30.0.2` tinha sido construido para uma familia mais antiga do `ffmpeg`, enquanto o sistema ja estava em outra geracao.

Conforme o trabalho avancou, apareceram outras faltas parecidas:

- `libpython3.11.so.1.0`
- `libx264.so.164`
- `libmbedtls.so.20`
- `libmbedcrypto.so.15`
- `libmbedx509.so.6`
- `libdatachannel.so.0.20`
- `libjuice.so.1.3.4`

Ou seja: o pacote do `OBS` antigo ate instalava, mas sozinho ele nao bastava para um Arch atual.

---

## Decisao tecnica tomada

Em vez de fazer downgrade do sistema inteiro, foi escolhida uma abordagem local no diretorio do usuario.

Motivos:

- fazer downgrade global de `ffmpeg`, `python`, `x264`, `mbedtls` e outras libs em um Arch rolling e arriscado;
- isso poderia quebrar navegador, player, ferramentas de video e outros programas;
- uma camada local e muito mais segura, porque afeta so o `OBS`.

Em resumo, foi criado:

- um `wrapper` chamado `obs` no `PATH` do usuario;
- um conjunto de bibliotecas de compatibilidade em `~/.local/opt/obs-ffmpeg6/lib`;
- um `ffmpeg 6.1.4` compilado localmente;
- um conjunto de headers NVIDIA compativel com o driver `470xx`.

---

## O que foi feito, passo a passo

### 1. Confirmar o ambiente e o pacote instalado

Primeiro foi confirmado que o sistema era `Arch Linux` e que o comando `obs` existia em `/usr/bin/obs`.

Tambem foi confirmado que:

- o pacote ativo era `obs-studio-git 32.1.0.r1.gb8ab531-1`;
- o cache local ja tinha `obs-studio-30.0.2-4`;
- a maquina usa `nvidia-470xx`.

### 2. Fazer o downgrade do pacote do OBS

O pacote do `OBS 30.0.2` foi instalado a partir do cache do `pacman`.

Importante:

- isso trocou o pacote do `OBS`;
- isso nao rebaixou automaticamente todas as dependencias antigas que ele esperava.

Por isso o binario nao abriu logo de cara.

### 3. Diagnosticar as bibliotecas faltantes

Foi usado `ldd` no `/usr/bin/obs` e nos plugins do `OBS` para descobrir exatamente o que estava faltando.

Principais diferencas entre o `OBS 30.0.2` e o sistema atual:

- `OBS 30.0.2` esperava `ffmpeg 6`
- o sistema tinha `ffmpeg 8`
- `OBS 30.0.2` esperava `Python 3.11`
- o sistema tinha `Python 3.14`
- `OBS 30.0.2` esperava `x264 .164`
- o sistema tinha `x264 .165`

### 4. Criar uma camada local de compatibilidade

Foi criada a pasta:

- `$HOME/.local/opt/obs-ffmpeg6/lib`

Ela passou a guardar as bibliotecas antigas que o `OBS 30.0.2` precisava, sem tocar nas bibliotecas oficiais do sistema.

### 5. Criar um wrapper local para o comando `obs`

Foi criado um wrapper de usuario para o comando `obs`.

Exemplo de caminho usado neste procedimento:

- `$HOME/.cargo/bin/obs`

Esse wrapper faz duas coisas:

- aponta o `LD_LIBRARY_PATH` para a pasta local de compatibilidade;
- chama o binario real `/usr/bin/obs`.

Observacao importante:

- `~/.cargo/bin` normalmente e associado a binarios instalados pelo ecossistema Rust;
- neste caso ele foi usado apenas porque ja estava antes de `/usr/bin` no `PATH` do usuario;
- em uma documentacao mais generica, o conceito correto e "um diretorio de binarios do usuario que venha antes de `/usr/bin`";
- se o sistema da pessoa tiver `~/.local/bin` antes de `/usr/bin`, esse seria um lugar mais natural.

Em outras palavras:

- quando o usuario digita `obs`, o shell encontra primeiro o wrapper;
- o wrapper prepara o ambiente;
- depois o OBS real e aberto com as bibliotecas certas.

### 6. Baixar bibliotecas antigas, mas so no espaco do usuario

Foram extraidas bibliotecas antigas de pacotes do `Arch Archive`, sem instalar esses pacotes no sistema inteiro.

Bibliotecas trazidas para a camada local:

- `libpython3.11.so.1.0`
- `libx264.so.164`
- `libmbedtls.so.20`
- `libmbedcrypto.so.15`
- `libmbedx509.so.6`
- `libdatachannel.so.0.20`
- `libjuice.so.1.3.4`

### 7. Compilar um `ffmpeg 6.1.4` local

Foi baixado o codigo-fonte do `ffmpeg 6.1.4` e ele foi compilado dentro da pasta do usuario.

Por que isso foi necessario:

- o `OBS 30.0.2` foi construido em volta da ABI do `ffmpeg 6`;
- pegar o `ffmpeg 6` do passado, pronto do archive, nao bastava, porque ele puxava outras dependencias antigas;
- recompilar localmente contra o sistema atual foi a forma mais limpa de manter compatibilidade.

Resultado:

- `OBS 30.0.2` voltou a abrir;
- os plugins principais tambem voltaram a carregar.

### 8. Descobrir por que o NVENC ainda nao aparecia

Mesmo com o `OBS` abrindo, ele estava caindo no encoder de software.

Foi feita uma verificacao direta contra a biblioteca do driver:

- `/usr/lib/libnvidia-encode.so.1`

Foi medido o limite maximo da API NVENC suportada pelo driver atual.

Resultado do probe:

- API maxima suportada pelo driver `470.256.02`: `11.1`

Isso foi decisivo.

Por que:

- headers NVIDIA muito novos pedem API mais nova;
- o driver `470xx` nao entrega isso;
- se o `ffmpeg` for construido com headers novos demais, o `NVENC` nao sobe corretamente para esse cenario.

### 9. Instalar headers NVIDIA compativeis

Foi instalado localmente um conjunto especifico de headers:

- `nv-codec-headers n11.1.5.3`

Local de instalacao:

- `$HOME/.local/opt/obs-ffmpeg6/nvcodec11`

Essa versao bate com o requisito do `ffmpeg 6.1.4` e continua dentro da familia que o driver `470xx` suporta.

### 10. Recompilar o `ffmpeg 6` com NVENC

Depois disso, o `ffmpeg 6.1.4` local foi recompilado com:

```text
--enable-nvenc
--disable-nvdec
--disable-cuvid
```

Importancia dessa escolha:

- o foco era habilitar encode por `NVENC`;
- nao era necessario forcar decode CUDA/CUVID para resolver o problema principal;
- isso reduz complexidade no ajuste.

Na etapa de configuracao, ficou confirmado:

- `CONFIG_H264_NVENC_ENCODER 1`
- `CONFIG_HEVC_NVENC_ENCODER 1`

Depois, a biblioteca final passou a conter:

- `h264_nvenc`
- `hevc_nvenc`

### 11. Validar no proprio OBS

A validacao final no log do `OBS` mostrou:

```text
info: NVENC supported
debug: encoder 'simple_video_stream' (ffmpeg_nvenc) created
```

Isso confirma que o `OBS 30.0.2` nao estava mais caindo no `x264` por falta de suporte e que o `NVENC` foi reconhecido no runtime.

---

## Arquivos e diretorios criados

### Arquivo principal de execucao

- exemplo: `$HOME/.cargo/bin/obs`

Funcao:

- wrapper local que prepara o ambiente e depois chama `/usr/bin/obs`.
- em um guia generico, isso pode ser qualquer diretorio pessoal de binarios que esteja antes de `/usr/bin` no `PATH`.

### Pasta com bibliotecas de compatibilidade

- `$HOME/.local/opt/obs-ffmpeg6/lib`

Funcao:

- guardar o `ffmpeg 6` local e as bibliotecas antigas que o `OBS 30.0.2` precisa.

### Pasta com headers NVIDIA usados no build

- `$HOME/.local/opt/obs-ffmpeg6/nvcodec11`

Funcao:

- armazenar o `nv-codec-headers n11.1.5.3`.

### Codigo-fonte e builds locais

- `$HOME/.local/src/ffmpeg-6.1.4`
- `$HOME/.local/src/ffmpeg-6.1.4-build`
- `$HOME/.local/src/ffmpeg-6.1.4-build-nvenc`
- `$HOME/.local/src/nv-codec-headers-11.1.5.3`

Funcao:

- guardar os fontes e os diretorios de compilacao usados no ajuste.

---

## Condicoes para isso continuar funcionando

Este ajuste depende de algumas condicoes:

- o wrapper do usuario precisa continuar existindo, por exemplo em `$HOME/.cargo/bin/obs`;
- a pasta `$HOME/.local/opt/obs-ffmpeg6/lib` nao pode ser apagada;
- o `PATH` do usuario precisa continuar encontrando o diretorio escolhido para esse wrapper antes de `/usr/bin`;
- o `OBS` instalado no sistema precisa continuar sendo o `30.0.2`;
- grandes atualizacoes do sistema podem exigir nova validacao.

---

## Desafios enfrentados

### 1. Arch Linux rolling nao gosta de binarios antigos isolados

O maior desafio foi o choque entre:

- um aplicativo antigo;
- um sistema moderno.

No Arch rolling, quase tudo muda de ABI com o tempo.

### 2. Nao bastava trocar so o pacote do OBS

O `OBS 30.0.2` dependia de versoes antigas de varias bibliotecas.

Entao o problema era de ecossistema, nao so de pacote.

### 3. O NVENC precisava casar com o driver 470xx

Esse foi o ponto mais sensivel.

O driver `470xx` suporta uma API maxima de `NVENC 11.1`.
Se fossem usados headers NVIDIA mais novos que isso, o build poderia ate compilar, mas o suporte nao ficaria coerente com o driver em runtime.

### 4. A GPU e antiga

A maquina usa uma `GTX 660`.

Isso importa porque:

- a linha `470xx` ja e um cenario de legado;
- o objetivo principal aqui foi recuperar o caminho `H.264 NVENC`;
- certos recursos mais novos podem nao existir nessa geracao de GPU.

---

## Como testar depois

### Teste rapido no terminal

Ver quem esta sendo chamado:

```bash
which obs
```

O esperado e:

```text
$HOME/.cargo/bin/obs
```

Se voce adaptar o procedimento para outro diretorio de binarios do usuario, o caminho esperado muda de acordo com a sua escolha.

Ver a versao:

```bash
obs --version
```

O esperado e:

```text
OBS Studio - 30.0.2-4
```

Ver se o NVENC aparece no log:

```bash
timeout 12s obs --safe-mode --verbose 2>&1 | rg -i 'NVENC supported|ffmpeg_nvenc'
```

O esperado e algo como:

```text
info: NVENC supported
debug: encoder 'simple_video_stream' (ffmpeg_nvenc) created
```

### Teste visual dentro do OBS

Abrir:

- `Settings`
- `Output`

No modo simples ou avancado, o encoder de video deve aparecer ligado ao caminho `NVENC`/`FFmpeg NVENC`.

Observacao importante:

- para uma `GTX 660`, o alvo mais realista e `H.264 NVENC`;
- `HEVC` pode existir no build do `ffmpeg`, mas isso nao significa que a GPU da epoca necessariamente entregue todos os recursos no uso real.

---

## Como desfazer tudo

Se um dia for preciso remover este ajuste local, basta apagar os itens criados no usuario:

```bash
rm -f "$HOME/.cargo/bin/obs"
rm -rf "$HOME/.local/opt/obs-ffmpeg6"
rm -rf "$HOME/.local/src/ffmpeg-6.1.4"
rm -rf "$HOME/.local/src/ffmpeg-6.1.4-build"
rm -rf "$HOME/.local/src/ffmpeg-6.1.4-build-nvenc"
rm -rf "$HOME/.local/src/nv-codec-headers-11.1.5.3"
```

Depois disso, o comando `obs` volta a depender apenas do que estiver instalado no sistema.

---

## Conclusao

O resultado final foi:

- `OBS Studio 30.0.2-4` funcionando em um Arch Linux atual;
- inicializacao normal do programa;
- plugins principais carregando;
- `NVENC` reconhecido e criado no runtime;
- sem downgrade global das bibliotecas do sistema.

Essa abordagem foi escolhida porque foi a forma mais segura de manter compatibilidade com um software mais antigo em um sistema rolling moderno, especialmente no cenario de `NVIDIA 470xx`.
