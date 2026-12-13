# Build log 01: root e limpeza de um HP 7 1800 para virar painel de tokens

2026-12-12 · Douglas

Este documento é o diário de bordo da primeira etapa do projeto open source de transformar um tablet Android de 2013 num painel sempre ligado que mostra o uso de tokens do Claude Code. Está escrito para ser publicado: explica o porquê de cada escolha, o que foi pesquisado, o que não funciona e onde entram as fotos e os resultados reais.

> Status: pesquisa concluída, passos ainda não executados. Os campos marcados com 📸 e ✍️ são para preencher durante a execução.

## 1. O projeto em uma frase

Um processo pequeno em Node/TypeScript no Mac lê o uso de tokens do Claude Code e serve uma página leve pela rede Wi-Fi de casa. O tablet antigo fica embaixo do monitor, abre essa página num navegador em modo quiosque e nunca desliga.

Esta etapa trata só do tablet: ganhar acesso root e tirar do Android tudo que consome memória sem ajudar o painel.

## 2. O hardware

| Item | Valor | Confiança |
| --- | --- | --- |
| Modelo | HP 7 1800 (vendido em 2013, muito no Walmart dos EUA) | alta |
| CPU | Intel Atom Z2460 (plataforma Medfield, x86, 1 núcleo com Hyper-Threading) | média: relatos de usuários no XDA em 2013 |
| RAM | 1 GB | alta |
| Tela | 7 polegadas, 1024x600 | alta |
| Android de fábrica | 4.1.2 Jelly Bean nos relatos | média |

Um detalhe que muda tudo: o HP 7 1800 **não é** o HP Slate 7 2800 nem o 4600. Os Slate 7 usam chips ARM (RockChip), têm câmera traseira e custavam mais. Quase todo tutorial de root e ROM que aparece buscando "HP Slate 7" é para esses modelos e não serve aqui. O 1800 é x86 da Intel, e isso define quais ferramentas funcionam.

📸 Foto do tablet e da tela Configurações > Sobre o tablet, depois do reset.

✍️ Versão exata do Android depois do reset: ____

## 3. Por que fazer root (e por que não um sistema do zero)

Com 1 GB de RAM, cada app do Google rodando em segundo plano tira memória do navegador que vai mostrar o painel. Root permite:

- desativar apps de sistema que não servem para nada aqui;
- fazer backup completo das partições, que é a única rede de segurança real deste aparelho;
- no futuro, ajustar coisas como manter a tela ligada e iniciar o painel sozinho no boot.

Por que não instalar um sistema novo do zero: não existe ROM customizada, LineageOS ou postmarketOS para o HP 7 1800. Os aparelhos Intel Medfield usam um firmware de baixo nível (IFWI) assinado pela fabricante. Um relato de 2014 no XDA, sobre aparelhos Intel da mesma época, descreve que mexer nesse firmware é o caminho mais curto para inutilizar o tablet. Então a estratégia é: manter o Android de fábrica, ganhar root e enxugar.

## 4. O que a pesquisa encontrou

O principal achado está num tópico do XDA aberto em novembro de 2013 por donos do HP 7 1800. Nele, vários usuários relatam sucesso com o **TwerkMyMoto**, um exploit do desenvolvedor jcase feito originalmente para o Motorola Razr i. O motivo de funcionar: o Razr i usa exatamente o mesmo processador, o Intel Atom Z2460. Em dezembro de 2013 um usuário do tópico escreveu que era "o único root funcionando para este aparelho", e outro relatou ter rooteado três unidades do HP 7 1800 com ele, no Android 4.1.2.

| Método | O que aconteceu no HP 7 1800 | Por quê |
| --- | --- | --- |
| TwerkMyMoto (jcase) | Funcionou, confirmado por vários usuários em dez/2013, Android 4.1.2 | Feito para o Razr i, mesma CPU Intel |
| Framaroot | Erro ao rodar | Exploits pensados para chips ARM específicos |
| Z4root | Deixou o sistema instável, precisou de reset | Ferramenta da era Android 2.x |
| Poot | Não instalou as bibliotecas | Não suporta o aparelho |
| Shuame | Sem sucesso | Ferramenta chinesa genérica |
| Kingo Root / KingRoot | Sem relato no aparelho | Código fechado; o KingRoot tem fama de instalar apps extras. Evitar |
| ROMs do HP Slate 7 | Não se aplicam | Os Slate 7 são ARM, o 1800 é x86 |

Decisão: usar o TwerkMyMoto, pelo comando adb, sem app de root de um clique.

## 5. Antes de começar: riscos

- Root sempre pode dar errado. Este tablet não tem firmware oficial fácil de achar em 2026, então um erro grave pode deixá-lo sem conserto.
- O root fica gravado na partição de sistema. Um reset de fábrica **não** remove o root. Para voltar ao estado original seria preciso o pacote de atualização oficial da HP, que hoje pode não estar mais disponível.
- Tudo aqui foi testado por outras pessoas em 2013, no Android 4.1.2. Se o seu tablet estiver em outra versão, o resultado pode mudar (veja a seção 13).

## 6. Pré-requisitos no Mac

1. Instalar as ferramentas do Android (adb):

```bash
brew install --cask android-platform-tools
adb version
```

2. No Mac não precisa instalar driver. Se o `adb devices` não enxergar o tablet, adicione o identificador de fabricante da HP:

```bash
mkdir -p ~/.android
echo 0x03F0 >> ~/.android/adb_usb.ini
adb kill-server && adb start-server
```

3. Usar um cabo USB que transmita dados (de preferência o original).

Observação: o Android 4.1 é anterior à tela de autorização "Permitir depuração USB deste computador?", então talvez nenhuma pergunta apareça no tablet. Isso é normal.

📸 Print do terminal com `adb version`.

## 7. Passo 1: preparar o tablet

1. Terminar o reset de fábrica e passar pela configuração inicial. Pode pular a conta Google por enquanto.
2. Conectar no Wi-Fi.
3. Anotar a versão do Android em Configurações > Sobre o tablet.
4. Ativar Opções do desenvolvedor: no 4.1 elas costumam já aparecer em Configurações. Se não aparecerem, tocar 7 vezes em "Número da versão".
5. Em Opções do desenvolvedor, ligar **Depuração USB**.

## 8. Passo 2: conectar via adb

```bash
adb devices
adb shell getprop ro.build.version.release
adb shell getprop ro.product.cpu.abi
adb shell cat /proc/meminfo | head -3
```

O esperado é ver o aparelho listado, a versão do Android e `x86` como arquitetura.

✍️ Guarde a saída do `meminfo`: ela é o "antes" da comparação de memória livre que vai para o post.

📸 Print do terminal com o tablet reconhecido.

## 9. Passo 3: rodar o TwerkMyMoto

O pacote se chama TwerkMyMoto-1.0.zip e está no tópico do jcase sobre o Motorola Razr i no XDA (o tópico do HP 7 1800 aponta para ele). Baixe só de lá. Dentro do zip vêm três arquivos: `su`, `rootme.sh` e `TwerkMyMoto.jar`.

Numa pasta própria no Mac:

```bash
mkdir -p ~/hp7-root && cd ~/hp7-root
unzip TwerkMyMoto-1.0.zip

adb push su /data/local/tmp/
adb push rootme.sh /data/local/tmp/
adb push TwerkMyMoto.jar /data/local/tmp/
adb shell chmod 755 /data/local/tmp/rootme.sh

# primeira rodada
adb shell /data/local/tmp/rootme.sh
adb reboot

# depois que o tablet ligar de novo
adb wait-for-device
adb shell /data/local/tmp/rootme.sh
```

Depois da segunda rodada o tablet reinicia sozinho em uns 40 a 50 segundos, segundo os relatos. É preciso ter paciência e não desconectar o cabo.

Se o `adb push` falhar com a versão atual do adb, vale tentar uma versão mais antiga das platform-tools. Não confirmei se isso acontece com aparelhos 4.1.

📸 Print do terminal durante cada rodada.

## 10. Passo 4: verificar o root

```bash
adb shell
su
id
```

Se o `id` mostrar `uid=0(root)`, deu certo.

Para ter o gerenciador de permissões de root no próprio tablet, os relatos usaram o app SuperSU (na época, versão 1.80 pela Play Store). Em 2026, com Android 4.1, a Play Store pode não funcionar mais nesse aparelho, e o SuperSU foi descontinuado. Como o painel não precisa de apps pedindo root, dá para seguir sem gerenciador nenhum e usar o root só pelo adb.

✍️ Resultado: ____

📸 Print do `uid=0(root)`.

## 11. Passo 5: backup das partições (fazer antes de qualquer limpeza)

Como não há firmware oficial fácil de achar, este backup é a única forma garantida de voltar atrás.

```bash
adb shell su -c "cat /proc/partitions"
adb shell su -c "ls -l /dev/block/platform/*/by-name"
```

Com os nomes das partições em mãos (procure boot, recovery e system), copie cada uma:

```bash
adb shell su -c "mkdir -p /sdcard/backup"
adb shell su -c "dd if=/dev/block/NOME_DA_PARTICAO of=/sdcard/backup/system.img"
adb pull /sdcard/backup ~/hp7-root/backup
```

Repita para boot e recovery. Guarde a pasta no Mac e de preferência numa segunda cópia.

Não sei os nomes exatos das partições deste aparelho; por isso o passo começa listando.

## 12. Se der bootloop

1. Desligue o tablet segurando o botão de energia.
2. Segure **Volume para cima + Energia** até aparecer o logo da HP e escolha Recovery (instrução de um atendente da HP no fórum oficial).
3. No recovery do Android (3e), use "wipe data/factory reset". Isso resolve problemas causados por apps e configurações, mas não desfaz mudanças na partição de sistema.
4. Se o problema for na partição de sistema e você já tiver o backup da seção 11, dá para regravá-la com `dd` se o adb funcionar no boot.
5. A HP distribuía um pacote de restauração (`update.zip`) para aplicar pelo cartão microSD no recovery, em "apply update from external storage". A página de suporte dela está arquivada e avisa que os links podem não funcionar mais. Não consegui confirmar se o arquivo ainda existe.

## 13. Se a versão do Android for diferente

- **4.1.x**: é a versão dos relatos de sucesso. Seguir como está.
- **4.2 ou mais nova**: o exploit pode ter sido corrigido. Antes de rodar, procurar relatos para a versão exata. Nesse caso também aparece a tela de autorização da depuração USB no tablet.

## 14. Limpeza: o que desativar

Primeiro, listar o que está instalado de fato. Não tenho a lista de apps de fábrica deste modelo, então a lista abaixo é a de um Android 4.1 típico com apps do Google; confira cada nome antes.

```bash
adb shell pm list packages -s > ~/hp7-root/pacotes-sistema.txt
```

Para desativar (reversível com `pm enable`):

```bash
adb shell su -c "pm disable com.android.email"
```

No Android 4.1 não existe `pm hide` (chegou no Android 5) e o `pm disable` provavelmente exige root, que é um dos motivos desta etapa. Prefira desativar a apagar: se algo quebrar, basta reativar.

**Pode desativar com segurança** (se existir no aparelho):

| Grupo | Pacotes |
| --- | --- |
| Apps do Google | com.google.android.gm, com.google.android.youtube, com.google.android.apps.maps, com.google.android.talk, com.google.android.apps.plus, com.google.android.music, com.google.android.apps.books, com.google.android.videos, com.google.android.apps.magazines, com.google.android.googlequicksearchbox, com.google.android.voicesearch, com.google.android.feedback, com.google.android.partnersetup |
| Apps do AOSP | com.android.email, com.android.exchange, com.android.calendar, com.android.gallery3d, com.android.music, com.android.musicfx, com.android.videoeditor, com.android.camera, com.android.soundrecorder, com.android.calculator2, com.android.deskclock, com.android.quicksearchbox, com.android.voicedialer, com.svox.pico |
| Enfeites | papéis de parede animados (`com.android.wallpaper.*`, com.android.noisefield, com.android.phasebeam, com.android.galaxy4, com.android.magicsmoke), `com.android.dreams.*` |
| Loja | com.android.vending, depois de instalar o que precisar |

**Não mexer:**

- android, com.android.systemui, com.android.settings, com.android.phone
- `com.android.providers.*` (configurações, mídia, downloads, contatos)
- com.android.packageinstaller, com.android.defcontainer, com.android.keychain, com.android.certinstaller, com.android.shell
- com.android.inputmethod.latin (o teclado, para configurar o Wi-Fi)
- o launcher padrão (com.android.launcher ou o da HP)
- com.google.android.gsf e com.google.android.gms, enquanto usar a Play Store
- o navegador que for virar quiosque (com.android.browser ou outro)
- **qualquer pacote `com.intel.*` ou `com.hp.*`**: são drivers e serviços do fabricante. Só desative depois de pesquisar o nome exato

Depois da limpeza, reinicie e rode de novo:

```bash
adb shell cat /proc/meminfo | head -3
```

✍️ Memória livre antes: ____ / depois: ____ (este número é ótimo para o post).

## 15. Ajustes para o modo painel

- Opções do desenvolvedor > **Permanecer ativo** (tela não apaga enquanto carrega).
- Escalas de animação de janela, transição e duração em **desligado**.
- Opções do desenvolvedor > **Limite de processos em segundo plano**: 1 ou 2.
- Bluetooth desligado; brilho fixo.

Uma consequência importante para o código do painel: o componente de web do Android 4.1 ainda é o WebKit antigo, não o Chromium (que só chegou no Android 4.4). A página precisa ser simples: JavaScript compilado para ES5, CSS sem recursos modernos e atualização por polling simples. O Chrome para Android parou de suportar o 4.1 por volta de 2019, então a última versão possível dele é antiga; não confirmei qual é.

## 16. O que eu não consegui verificar

- Se o TwerkMyMoto funciona em versões depois do 4.1.2.
- O código-fonte do TwerkMyMoto: um blog da época diz que está no GitHub do jcase, mas não abri.
- Se o pacote de restauração oficial da HP ainda está disponível para download.
- A lista exata de apps de fábrica do HP 7 1800 e os nomes das partições.
- Se versões atuais do adb têm algum problema com aparelhos Android 4.1.

## 17. Fontes

- Tópico do XDA dos donos do HP 7 1800 (nov/dez 2013), com os relatos de root pelo TwerkMyMoto: https://xdaforums.com/t/new-hp-slate-7-intel-cpu-1800la.2548742/
- Tópico do XDA com as tentativas que falharam (Framaroot, Z4root, Poot): https://xdaforums.com/t/q-how-do-i-root-hewlett-packard-hp-7-1800-android-4-1-2-tablet.2637882/
- Fórum da HP sobre firmware e recovery do HP 7 1800: https://h30434.www3.hp.com/t5/Tablets-and-Mobile-Devices-Ready-Only/Need-the-Firmware-file-for-HP-7-1800-Tablet/m-p/6972946
- Blog sobre o root do Razr i pelo jcase (mesma CPU Atom Z2460): https://androiddevicedev.blogspot.com/2013/11/jcase-roots-moto-razr-i-without.html

## 18. Rascunho de ganchos para o post

- Um tablet de 2013 que custava US$ 89 virando painel de IA em 2026.
- O root que funcionou veio de um celular Motorola, por causa de um processador Intel em comum.
- Quanto de RAM sobrou depois de tirar o que não servia (número da seção 14).
