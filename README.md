<div align="center">

<img src="assets/iryx-icon-512.png" width="120" alt="Iryx Web Browser">

# Iryx Web Browser

**Navegador leve, sem telemetria e sem rastreadores.**

<a href="https://www.iryxia.com"><img src="assets/selo-iryx.png" alt="Feito pela Iryx" width="180"></a>

![versão](https://img.shields.io/badge/vers%C3%A3o-2.0.0-060606?style=flat-square)
![preço](https://img.shields.io/badge/pre%C3%A7o-gr%C3%A1tis-D8FF1A?style=flat-square)
![rastreadores](https://img.shields.io/badge/rastreadores-0-D8FF1A?style=flat-square)
![telemetria](https://img.shields.io/badge/telemetria-desligada-D8FF1A?style=flat-square)

### [Baixar a versão mais nova](https://github.com/Thryki/Iryx-Web-Browser/releases/latest)

Windows · macOS · Linux

</div>

<br>

## O que é

O **Iryx Web Browser** é um navegador para quem quer **privacidade**, **pouco ruído** e **desempenho**. Ele usa o motor do Chromium e deixa de fora a telemetria, o inchaço e os recursos que ninguém pediu.

Na Iryx, a tecnologia trabalha para a pessoa, e não o contrário. O que você faz no navegador fica no seu computador.

<br>

## Baixar

Abra a [versão mais nova](https://github.com/Thryki/Iryx-Web-Browser/releases/latest) e escolha o arquivo do seu sistema:

| Seu sistema | Arquivo |
| :--- | :--- |
| Windows 10 ou 11 | `Iryx-Web-Browser-Setup-<versão>-x64.exe` (instalador) |
| Windows, sem instalar | `Iryx-Web-Browser-Portable-<versão>-x64.exe` (portátil) |
| Mac com chip Apple (M1 ou mais novo) | `Iryx-Web-Browser-<versão>-arm64.dmg` |
| Mac com processador Intel | `Iryx-Web-Browser-<versão>-x64.dmg` |
| Ubuntu, Debian e parecidos | `iryx-web-browser_<versão>_amd64.deb` |
| Outro Linux | `Iryx-Web-Browser-<versão>-x86_64.AppImage` |

<br>

## Primeira instalação

O app ainda não tem assinatura digital. Por isso, o sistema avisa na primeira vez.

**Windows**
1. Abra o instalador.
2. Se aparecer "O Windows protegeu o computador", clique em **Mais informações**.
3. Clique em **Executar assim mesmo**.

**macOS**
1. Abra o `.dmg` e arraste o app para a pasta **Aplicativos**.
2. Abra o app. O macOS vai bloquear na primeira vez.
3. Abra **Ajustes do Sistema → Privacidade e Segurança** e clique em **Abrir Mesmo Assim**.
4. Se o macOS disser que o app "está danificado", rode no Terminal:
   ```bash
   xattr -cr "/Applications/Iryx Web Browser.app"
   ```

**Linux (.deb)**
1. Instale com `sudo apt install ./iryx-web-browser_<versão>_amd64.deb`.
2. Abra pelo menu de apps.

<br>

## Privacidade

- **Zero telemetria e zero rastreadores.** Nenhum dado de navegação, clique ou histórico sai do seu computador.
- **Permissões negadas por padrão.** Notificações, microfone e câmera começam desligados.
- **Janela privada de verdade** (`Ctrl + Shift + N`): tudo em memória, sem histórico e sem cookies em disco.
- **Buscadores privados:** DuckDuckGo é o padrão; Brave Search e Ecosia estão entre as opções.
- **Navegador padrão só se você quiser.** O app pergunta uma vez, na primeira abertura.
- **Atualização:** ao abrir, o app consulta esta página para saber se há versão nova e pergunta antes de baixar. Nenhum dado de navegação vai junto. (No Mac, baixe a versão nova por aqui.)

<br>

## Recursos

- **Abas** que você arrasta entre janelas sem recarregar a página, e abas fixadas.
- **Extensões** da Chrome Web Store ou de uma pasta sua.
- **16 temas**, zoom da interface e zoom lembrado por site.
- **Favoritos**, **histórico** com busca e **downloads** com progresso.
- **Uso de CPU e memória** em tempo real no cabeçalho.
- **Nova aba do Iryx**, onde o app abre: a palavra IRYX em cubos 3D, a busca e os seus sites fixados, sem nenhum pedido à internet.

<br>

## Licença

O Iryx Web Browser é **grátis para usar** e tem **código fechado**. Copiar, mudar, redistribuir ou vender o programa não é permitido. Leia a [licença de uso](LICENSE).

O programa usa componentes de terceiros, como o Electron, o Chromium e os ícones Lucide. Cada um segue a licença dele, e os avisos vêm junto com o app.

<br>

## English

**Iryx Web Browser** is a lightweight Chromium-based browser with no telemetry and no trackers. It is free to use and closed source. [Download the latest version](https://github.com/Thryki/Iryx-Web-Browser/releases/latest) for Windows, macOS or Linux. The builds are not code-signed yet, so Windows and macOS warn on the first launch. See the [license](LICENSE) (in Portuguese, with an English summary).

---

<sub>Feito pela [Iryx](https://www.iryxia.com), em Brasília. **Você decide. O Iryx também.**</sub>
