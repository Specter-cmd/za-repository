# VEGA 7 LOW SPEC — Auditoria técnica (fase 1)

Fork: `Specter-cmd/za-repository` (origin), ramo `vega7-low-spec`.
Base: `MrWifi1143/LZA-Recomp`, ramo `LegendsZA` (upstream), commit `f5d0625` (2026-11-21, LegendsZA-v1.3.1).

> **Nenhum número de desempenho neste documento foi medido.** A auditoria é só de código e do changelog.
> O ambiente onde foi feita não tem GPU, nem Windows, nem ficheiros do jogo. Todas as medições têm de ser
> feitas no Acer A315-44P.

## 1. Estrutura do repositório

| Pasta | O que é |
|---|---|
| `tools/` | Gerador em Python (`gen.py`, `lifter.py`, `passes.py`, `patches.py`): traduz o código ARM64 do jogo para C. Corre no teu PC durante a instalação. |
| `runtime/` | Programa que substitui o sistema da Switch: kernel, serviços, áudio, input, definições, launcher. |
| `runtime/nvn/` | Implementação da API gráfica NVN da Switch. `maxwell/` traduz os shaders da GPU Maxwell; `vulkan/` é o backend Vulkan (`exec.c`, com ~7700 linhas, é o núcleo da renderização). |
| `runtime/hle/` | Patches específicos do Z-A (`za_fixes.c`: resolução, sombras, distância de desenho, tamanho do heap). |
| `third_party/` | imgui, lua, mbedtls e outros. |
| `contrib/` | Plugins opcionais (Lua, servidor online, relay do Steam). |

Com 650 commits de histórico, está todo preservado no fork. O repositório não traz ficheiros do jogo, e o
`.gitignore` já bloqueia `*.nsp`, `*.xci`, `*.keys`, `extracted/`, `generated/` e `build/`.

## 2. Estado do desenvolvimento

- Versão atual: **LegendsZA-v1.3.1**. A secção "Unreleased" do changelog está vazia.
- Só suporta o **Z-A 2.0.2** da Switch 1 (base 1.0.0 + update 2.0.2, build `B1F12FD919EAE86A`).
- O próprio README dá o jogo como jogável até Lumiose free roam. O autor testa em Linux com uma RTX 4090;
  o Windows é testado em Wine. **Nunca foi testado oficialmente numa Vega 7.**
- O changelog regista relatos de uma **RX Vega 8 de portátil** (falhas de memória a 2,75 GB, corrigidas na
  1.2.4) e de vários problemas em Radeon que já foram corrigidos.

## 3. Compatibilidade do hardware

| Requisito | O teu PC | Estado |
|---|---|---|
| CPU com AVX2 | Ryzen 5 5500U (Zen 2, 6 núcleos / 12 threads) | OK |
| Vulkan 1.3 | Radeon Vega 7 com o driver AMD Adrenalin | OK em princípio (confirmar com o driver instalado) |
| RAM | 16 GB partilhados com a gráfica | OK, mas é o recurso mais apertado |
| Disco | ~25 GB livres durante a instalação | confirmar |
| Estabilidade do Windows | ecrãs azuis 0x139, timeouts da GPU 0x141, build Insider | **bloqueante: resolver antes de testar** |

As recomendações automáticas do launcher (`runtime/ui/launcher_lg.mm`, linha ~1117) põem qualquer
gráfica integrada no escalão mais baixo: **720p, 30 fps, sombras e distância de desenho da Switch**.
Com 12 threads, não liga o "shader loading: don't wait".

## 4. Compatibilidade do Vulkan com a Vega 7

O código já tem caminhos próprios para o que a Vega faz de diferente:

- **Wave64**: a Vega (GCN 5) só tem subgrupos de 64 lanes. Os shaders da Switch esperam 32. O runtime
  deteta isto (`device.c`, ~linha 356) e emula as operações de warp em "fatias" de 32 lanes.
  Funciona, mas cada operação dessas custa mais.
- **Driver AMD do Windows**: shaders sem `break` (`g_maxwell_no_break`), para contornar um bug do compilador
  da AMD.
- **Memória do jogo**: o driver AMD do Windows não consegue fazer sparse binding de memória do sistema, por
  isso usa a "chunk table" (`gpuheap.c`): pedaços de 64 MB importados à medida, com uma indireção extra nos
  shaders.
- **ASTC**: as Radeon de secretária e de portátil não têm ASTC em hardware. As texturas são descodificadas
  para RGBA8 (`astc.c`), o que ocupa até 8x mais memória do que na Switch.
- **Device lost**: desde a 1.3.0, o `lasrecomp.log` regista os shaders envolvidos e pode saltar automaticamente
  um shader que bloqueou a GPU duas vezes.

## 5. Otimizações de baixo nível que já existem

Já se podem usar sem mudar código (`larecomp.ini`, ao lado do exe):

| Chave | Valores úteis para a Vega 7 |
|---|---|
| `render_height` | `540`, `480` ou até `360` (aceita 360–4320) |
| `resolution` | `50%`, `25%`, `dynamic` (fração do ecrã) |
| `fps` | `30` (o do jogo) ou `45` |
| `upscaler` | FSR 1 (por omissão) ou bilinear |
| anti-aliasing | SMAA ou desligado |
| `shadows` / `crowd` / `detail` | `0` = os da Switch (o mínimo atual) |
| `shader_loading` | `nowait` (desenhos com shaders por compilar são saltados, menos travões) |
| `extra_workers` | `auto`, ou `0` para usar só os 3 workers da Switch |
| `render_thread` | `1` (por omissão) |

Atenção: o Z-A desenha a cena a **0,65 da resolução interna** e depois amplia (`za_fixes.c`). Com
"720p", a cena 3D já é de cerca de 832×468. Com 480p seria cerca de 555×312, o que pode ficar muito borrado.

## 6. Prováveis gargalos na Vega 7 (hipóteses, por medir)

1. **GPU**: o autor diz que são as GPUs fracas que limitam o jogo (comentário em `launcher_lg.mm`). Na Vega 7
   juntam-se as fatias de warp, a chunk table e os shaders traduzidos.
2. **Memória partilhada**: o heap do jogo tem 3,5 GB ou mais, a que se somam as texturas ASTC descodificadas e
   o Windows. Com 16 GB deve chegar, mas o teu DxDiag mostrava ~29 GB de memória comprometida, o que tem de
   ser explicado antes.
3. **Limite de energia**: o 5500U tem ~15 W partilhados entre CPU e GPU. Muito trabalho na CPU (geração do
   código, compilação de shaders, threads do jogo) tira margem à gráfica.
4. **Compilação de shaders**: há travões na primeira vez que cada shader aparece.
5. **Instalação**: a primeira geração e compilação do código do jogo vai demorar bastante neste CPU.

## 7. Plano de otimização realista

**Fase A — Estabilizar e medir (sem mudar código)**
1. Resolver os ecrãs azuis e os timeouts da GPU (driver Adrenalin, chipset e BIOS da Acer, sair do Insider).
2. Instalar a release oficial v1.3.1 com os **teus próprios** dumps 2.0.2.
3. Baseline com as definições recomendadas (720p, 30 fps): ligar `show_fps`, jogar 10 min em 3 sítios
   (estação, Lumiose de dia, uma batalha) e guardar o `lasrecomp.log` (linhas `[mem]` a cada 30 s).
4. Medir FPS e tempos de frame com o PresentMon ou o overlay do AMD Adrenalin (FPS, % de GPU, % de CPU).

**Fase B — Perfil "VEGA 7 LOW SPEC" (mudança pequena e reversível)**
- Preset no launcher que só aplica chaves que já existem: 540p, 30 fps, SMAA desligado, FSR 1, sombras,
  crowd e detail a 0, `shader_loading = nowait`. Testar também `extra_workers = 0` contra `auto`.
- Mantém todas as definições originais, porque é só mais uma opção.

**Fase C — Mudanças no motor, só onde as medições mostrarem ganho**
- Sombras abaixo das da Switch (mapa de 512), se as medições mostrarem custo de GPU nas sombras.
- Qualidade de texturas: saltar o mip de topo das texturas ASTC descodificadas (cerca de 4x menos memória
  nessas texturas).
- Avaliar a cache e o warmup de pipelines (`warmup.c`, `vcache.c`) para reduzir os travões.
- Cada mudança vai num commit próprio e é comparada com a baseline.

**Manutenção**: `git fetch upstream` e `git merge upstream/LegendsZA` a cada release oficial.

## 8. Preparar o Windows (comandos explicados)

No PowerShell (Win + X → Terminal):

```powershell
winget install --id Git.Git -e
```
Instala o Git, o programa que guarda o histórico do código e fala com o GitHub.

```powershell
winget install --id Python.Python.3.12 -e
```
Instala o Python. O `tools/windows/build.py` precisa dele para compilar o exe no Windows.

```powershell
mkdir C:\dev; cd C:\dev
git clone -b vega7-low-spec https://github.com/Specter-cmd/za-repository.git za
cd za
```
Cria a pasta `C:\dev` (num disco NTFS e num caminho curto), descarrega o teu fork já no ramo de otimização e
entra na pasta.

```powershell
git remote add upstream https://github.com/MrWifi1143/LZA-Recomp.git
git remote set-url --push upstream NAO-ENVIAR
git remote -v
```
Adiciona o projeto original com o nome `upstream`, para receberes as novidades dele. Torna impossível enviar
alterações para lá por engano e mostra a lista de remotes para confirmares.

```powershell
git fetch upstream
```
Descarrega as novidades do original **sem mudar nada** nos teus ficheiros.

Para compilar o exe é ainda preciso a pasta `LZA_WINBUILD` (SDL 3, shaderc, FFmpeg, zig 0.17.0), descrita em
`tools/windows/README.md`. **A Fase A não precisa de compilar nada**, porque usa a release oficial.

## Regras do projeto

- Nunca fazer commit de `extracted/`, `generated/`, `build/`, `save/`, `*.keys`, `*.nsp` ou `*.xci`.
- Usar só os teus próprios dumps. Não correr launchers ou exes de origem desconhecida.
- Não alterar o repositório original (o push para o `upstream` está desativado).
