# Rust Mix

<table align="center">
  <tr>
    <td><img src="screenshots/v3.9-01-rustmix.png" alt="Rust Mix v3.9 main mixer" width="480"></td>
    <td><img src="screenshots/v3.9-02-rustvbn.png" alt="Rust VBN v3.9 network mixer" width="480"></td>
  </tr>
  <tr>
    <td><img src="screenshots/v3.9-03-channel-controls.png" alt="Rust Mix v3.9 channel controls" width="480"></td>
    <td><img src="screenshots/screenshots/v3.9-14-settings.png" alt="Rust VBN v3.9 settings" width="480"></td>
  </tr>
</table>

## Choose a language / Выберите язык / Selecciona un idioma / 选择语言 / Escolha um idioma / Sprache wählen / 言語を選択 / 언어 선택

Click a language to expand its description.

<details open>
<summary>English</summary>

**Windows audio mixer written in Rust.** This README covers the current **v3.9** release and the original **v1** release.

### Releases

| Version | Description |
| --- | --- |
| **v3.9** | Current full version with eight mixer channels, four output routes, and the Rust VBN network mixer. |
| **v1** | Original WinMM version with up to eight inputs and two outputs carrying the same mix. |

Executables and source archives are available on the [GitHub Releases page](https://github.com/grtgee/Rust-Mix/releases).

### Rust Mix v3.9

- Eight input channels with per-channel volume, mute, Gate, EQ, and Compressor controls.
- Four output routes and a master level control.
- Separate four-channel Rust VBN network mixer. Rust VBN uses its own PCM stereo format, is not compatible with VBAN, and sends audio without encryption.
- Themes, hotkeys, system tray controls, interface sounds, and a small LCD with games and animations.

Settings are stored in `%LOCALAPPDATA%\RustMix\config.json`. A portable `rustmix-config.json` can be placed next to the executable.

### Original RustMix v1

The first release uses Windows Multimedia (WinMM), PCM 16-bit audio at 44.1 or 48 kHz, and stereo outputs. It supports one to eight input channels and up to two outputs with the same final mix. Each input has volume, mute, Gate, EQ, and Compressor controls. The original source archive is `RustMix-source.zip`; v1 settings use `rustmix-settings.txt` beside the executable.

### Known issue: virtual audio cable

I know that virtual cable support is currently unavailable. The virtual cable driver requires a paid subscription, which I cannot afford right now. Once I have raised enough funds, I plan to pay for the subscription and restore cable support. The mixer itself can still use available Windows audio devices.

### Build from source

On Windows, install Rust with the MSVC toolchain and Windows SDK. For v3.9, run:

```powershell
cargo build --release --locked
```

The v1 source archive has its own build instructions in its README.

### Support the project

If Rust Mix is useful to you, you can support its development here:

<p align="center">
  <a href="https://boosty.to/qeniyt/donate"><strong>💜 Donate on Boosty</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://ko-fi.com/qeniyt"><strong>☕ Support on Ko-fi</strong></a>
</p>

</details>

<details>
<summary>Русский</summary>

**Аудиомикшер для Windows, написанный на Rust.** В этом README описаны актуальная версия **v3.9** и первая версия **v1**.

### Выпуски

| Версия | Описание |
| --- | --- |
| **v3.9** | Полная версия: восемь каналов микшера, четыре маршрута вывода и сетевой микшер Rust VBN. |
| **v1** | Первая версия на WinMM: до восьми входов и два выхода с одним и тем же миксом. |

Исполняемые файлы и архивы с исходным кодом доступны на странице [GitHub Releases](https://github.com/grtgee/Rust-Mix/releases).

### Rust Mix v3.9

- Восемь входных каналов с отдельной громкостью, отключением звука, Gate, эквалайзером и компрессором.
- Четыре маршрута вывода и регулятор общей громкости.
- Отдельный сетевой микшер Rust VBN на четыре канала. Он использует собственный формат PCM stereo, несовместим с VBAN и передаёт звук без шифрования.
- Темы, горячие клавиши, системный трей, звуки интерфейса и небольшой LCD-экран с играми и анимациями.

Настройки хранятся в `%LOCALAPPDATA%\RustMix\config.json`. Рядом с исполняемым файлом можно разместить переносной `rustmix-config.json`.

### Первая версия RustMix v1

Первая версия использует Windows Multimedia (WinMM), PCM 16-bit с частотой 44,1 или 48 кГц и стереовыходы. Она поддерживает от одного до восьми входных каналов и до двух выходов с одним и тем же итоговым миксом. У каждого входа есть громкость, отключение звука, Gate, эквалайзер и компрессор. Архив исходного кода называется `RustMix-source.zip`; настройки v1 хранятся в `rustmix-settings.txt` рядом с программой.

### Известная проблема: виртуальный аудиокабель

Я знаю, что поддержка виртуального кабеля сейчас недоступна. Для драйвера виртуального кабеля нужна платная подписка, которую я пока не могу оплатить. Когда удастся собрать достаточно средств, я планирую оплатить подписку и вернуть поддержку кабеля. При этом микшер может работать с доступными аудиоустройствами Windows.

### Сборка из исходного кода

В Windows установите Rust с MSVC toolchain и Windows SDK. Для v3.9 выполните:

```powershell
cargo build --release --locked
```

Инструкции по сборке v1 находятся в README внутри архива с исходным кодом.

### Поддержать проект

Если Rust Mix оказался полезен, поддержать его разработку можно здесь:

<p align="center">
  <a href="https://boosty.to/qeniyt/donate"><strong>💜 Поддержать на Boosty</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://ko-fi.com/qeniyt"><strong>☕ Поддержать на Ko-fi</strong></a>
</p>

</details>

<details>
<summary>Español</summary>

**Mezclador de audio para Windows escrito en Rust.** Este README describe la versión actual **v3.9** y la versión original **v1**.

### Versiones

| Versión | Descripción |
| --- | --- |
| **v3.9** | Versión completa actual con ocho canales de mezcla, cuatro rutas de salida y el mezclador de red Rust VBN. |
| **v1** | Versión original basada en WinMM, con hasta ocho entradas y dos salidas que reciben la misma mezcla. |

Los ejecutables y los archivos con el código fuente están disponibles en [GitHub Releases](https://github.com/grtgee/Rust-Mix/releases).

### Rust Mix v3.9

- Ocho canales de entrada con controles independientes de volumen, silencio, Gate, ecualizador y compresor.
- Cuatro rutas de salida y un control de volumen maestro.
- Mezclador de red Rust VBN independiente de cuatro canales. Rust VBN utiliza su propio formato PCM estéreo, no es compatible con VBAN y transmite audio sin cifrar.
- Temas, atajos de teclado, controles en la bandeja del sistema, sonidos de interfaz y una pequeña pantalla LCD con juegos y animaciones.

La configuración se guarda en `%LOCALAPPDATA%\RustMix\config.json`. También se puede colocar un archivo portátil `rustmix-config.json` junto al ejecutable.

### RustMix v1 original

La primera versión utiliza Windows Multimedia (WinMM), audio PCM de 16 bits a 44,1 o 48 kHz y salidas estéreo. Admite de uno a ocho canales de entrada y hasta dos salidas con la misma mezcla final. Cada entrada cuenta con controles de volumen, silencio, Gate, ecualizador y compresor. El archivo original con el código fuente es `RustMix-source.zip`; la configuración de v1 se guarda en `rustmix-settings.txt`, junto al ejecutable.

### Problema conocido: cable de audio virtual

Sé que la compatibilidad con el cable virtual no está disponible por ahora. El controlador del cable virtual requiere una suscripción de pago que actualmente no puedo costear. Cuando reúna fondos suficientes, espero pagar la suscripción y restablecer la compatibilidad con el cable. Mientras tanto, el mezclador puede usar los dispositivos de audio disponibles en Windows.

### Compilar desde el código fuente

En Windows, instala Rust con la cadena de herramientas MSVC y Windows SDK. Para v3.9, ejecuta:

```powershell
cargo build --release --locked
```

El archivo de código fuente de v1 incluye sus propias instrucciones de compilación en el README.

### Apoya el proyecto

Si Rust Mix te resulta útil, puedes apoyar su desarrollo aquí:

<p align="center">
  <a href="https://boosty.to/qeniyt/donate"><strong>💜 Donar en Boosty</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://ko-fi.com/qeniyt"><strong>☕ Apoyar en Ko-fi</strong></a>
</p>

</details>

<details>
<summary>中文</summary>

**使用 Rust 编写的 Windows 音频混音器。** 本 README 介绍当前的 **v3.9** 版本和最初的 **v1** 版本。

### 版本

| 版本 | 说明 |
| --- | --- |
| **v3.9** | 当前完整版本，包含八个混音通道、四个输出路由和 Rust VBN 网络混音器。 |
| **v1** | 最初的 WinMM 版本，最多支持八路输入和两个播放相同混音的输出。 |

可执行文件和源代码压缩包可在 [GitHub Releases](https://github.com/grtgee/Rust-Mix/releases) 获取。

### Rust Mix v3.9

- 八个输入通道，每个通道都可单独调节音量、静音、Gate、均衡器和压缩器。
- 四个输出路由和主音量控制。
- 独立的四通道 Rust VBN 网络混音器。Rust VBN 使用自己的 PCM 立体声格式，与 VBAN 不兼容，且传输的音频未经加密。
- 支持主题、快捷键、系统托盘控制、界面音效，以及带有小游戏和动画的小型 LCD 屏幕。

设置保存在 `%LOCALAPPDATA%\RustMix\config.json`。也可以将便携版 `rustmix-config.json` 放在可执行文件旁边。

### 最初的 RustMix v1

最初的版本使用 Windows Multimedia（WinMM）、44.1 或 48 kHz 的 16 位 PCM 音频以及立体声输出。它支持一到八个输入通道，并最多支持两个输出；两个输出播放相同的最终混音。每个输入都提供音量、静音、Gate、均衡器和压缩器控制。原始源代码压缩包名为 `RustMix-source.zip`；v1 的设置文件 `rustmix-settings.txt` 与可执行文件放在一起。

### 已知问题：虚拟音频线

我知道目前虚拟音频线功能暂不可用。虚拟音频线驱动需要付费订阅，目前我无力支付。筹集到足够资金后，我计划购买订阅并恢复虚拟音频线支持。在此期间，混音器仍可使用 Windows 中可用的音频设备。

### 从源代码构建

在 Windows 上安装带有 MSVC 工具链的 Rust 和 Windows SDK。构建 v3.9 时运行：

```powershell
cargo build --release --locked
```

v1 源代码压缩包中的 README 提供了该版本自己的构建说明。

### 支持项目

如果 Rust Mix 对你有帮助，可以通过以下方式支持项目开发：

<p align="center">
  <a href="https://boosty.to/qeniyt/donate"><strong>💜 在 Boosty 上捐助</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://ko-fi.com/qeniyt"><strong>☕ 在 Ko-fi 上支持</strong></a>
</p>

</details>

<details>
<summary>Português</summary>

**Mixer de áudio para Windows escrito em Rust.** Este README descreve a versão atual **v3.9** e a versão original **v1**.

### Versões

| Versão | Descrição |
| --- | --- |
| **v3.9** | Versão completa atual, com oito canais de mixagem, quatro rotas de saída e o mixer de rede Rust VBN. |
| **v1** | Versão original baseada em WinMM, com até oito entradas e duas saídas que recebem a mesma mixagem. |

Os executáveis e os arquivos com o código-fonte estão disponíveis em [GitHub Releases](https://github.com/grtgee/Rust-Mix/releases).

### Rust Mix v3.9

- Oito canais de entrada com controles individuais de volume, mudo, Gate, equalizador e compressor.
- Quatro rotas de saída e controle de volume mestre.
- Mixer de rede Rust VBN independente com quatro canais. O Rust VBN usa seu próprio formato PCM estéreo, não é compatível com VBAN e transmite áudio sem criptografia.
- Temas, atalhos de teclado, controles na bandeja do sistema, sons da interface e uma pequena tela LCD com jogos e animações.

As configurações ficam em `%LOCALAPPDATA%\RustMix\config.json`. Também é possível colocar um arquivo portátil `rustmix-config.json` ao lado do executável.

### RustMix v1 original

A primeira versão usa Windows Multimedia (WinMM), áudio PCM de 16 bits a 44,1 ou 48 kHz e saídas estéreo. Ela aceita de um a oito canais de entrada e até duas saídas com a mesma mixagem final. Cada entrada possui controles de volume, mudo, Gate, equalizador e compressor. O arquivo original com o código-fonte é `RustMix-source.zip`; as configurações da v1 ficam em `rustmix-settings.txt`, ao lado do executável.

### Problema conhecido: cabo de áudio virtual

Sei que o suporte ao cabo virtual está indisponível no momento. O driver do cabo virtual exige uma assinatura paga, que não consigo pagar agora. Quando eu conseguir arrecadar fundos suficientes, pretendo pagar a assinatura e restaurar o suporte ao cabo. Enquanto isso, o mixer ainda pode usar os dispositivos de áudio disponíveis no Windows.

### Compilar a partir do código-fonte

No Windows, instale o Rust com a toolchain MSVC e o Windows SDK. Para a v3.9, execute:

```powershell
cargo build --release --locked
```

O arquivo do código-fonte da v1 inclui instruções próprias de compilação no README.

### Apoie o projeto

Se o Rust Mix for útil para você, é possível apoiar o desenvolvimento aqui:

<p align="center">
  <a href="https://boosty.to/qeniyt/donate"><strong>💜 Doar no Boosty</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://ko-fi.com/qeniyt"><strong>☕ Apoiar no Ko-fi</strong></a>
</p>

</details>

<details>
<summary>Deutsch</summary>

**Ein mit Rust entwickelter Audiomixer für Windows.** Dieses README beschreibt die aktuelle Version **v3.9** und die ursprüngliche Version **v1**.

### Versionen

| Version | Beschreibung |
| --- | --- |
| **v3.9** | Aktuelle Vollversion mit acht Mischkanälen, vier Ausgaberouten und dem Rust-VBN-Netzwerkmixer. |
| **v1** | Ursprüngliche WinMM-Version mit bis zu acht Eingängen und zwei Ausgängen, die denselben Mix ausgeben. |

Ausführbare Dateien und Quellcodearchive findest du auf der Seite [GitHub Releases](https://github.com/grtgee/Rust-Mix/releases).

### Rust Mix v3.9

- Acht Eingangskanäle mit separater Lautstärke, Stummschaltung, Gate, Equalizer und Kompressor.
- Vier Ausgaberouten und ein Master-Lautstärkeregler.
- Separater Rust-VBN-Netzwerkmixer mit vier Kanälen. Rust VBN verwendet ein eigenes PCM-Stereoformat, ist nicht mit VBAN kompatibel und überträgt Audio unverschlüsselt.
- Designs, Tastenkürzel, Steuerung über die Taskleiste, Interface-Sounds und ein kleines LCD mit Spielen und Animationen.

Die Einstellungen werden unter `%LOCALAPPDATA%\RustMix\config.json` gespeichert. Eine portable `rustmix-config.json` kann neben der ausführbaren Datei abgelegt werden.

### Ursprüngliches RustMix v1

Die erste Version verwendet Windows Multimedia (WinMM), 16-Bit-PCM-Audio mit 44,1 oder 48 kHz und Stereoausgänge. Sie unterstützt einen bis acht Eingangskanäle sowie bis zu zwei Ausgänge mit demselben Gesamtmix. Jeder Eingang verfügt über Lautstärke, Stummschaltung, Gate, Equalizer und Kompressor. Das ursprüngliche Quellcodearchiv heißt `RustMix-source.zip`; die Einstellungen von v1 stehen in `rustmix-settings.txt` neben der ausführbaren Datei.

### Bekanntes Problem: virtuelles Audiokabel

Mir ist bekannt, dass die Unterstützung für das virtuelle Kabel derzeit nicht verfügbar ist. Der Treiber für das virtuelle Kabel benötigt ein kostenpflichtiges Abonnement, das ich mir momentan nicht leisten kann. Sobald genügend Geld zusammengekommen ist, möchte ich das Abonnement bezahlen und die Kabelunterstützung wiederherstellen. Der Mixer kann weiterhin verfügbare Windows-Audiogeräte verwenden.

### Aus dem Quellcode erstellen

Installiere unter Windows Rust mit der MSVC-Toolchain und das Windows SDK. Für v3.9 führe Folgendes aus:

```powershell
cargo build --release --locked
```

Das Quellcodearchiv von v1 enthält eigene Build-Anweisungen in seinem README.

### Projekt unterstützen

Wenn Rust Mix für dich nützlich ist, kannst du die Entwicklung hier unterstützen:

<p align="center">
  <a href="https://boosty.to/qeniyt/donate"><strong>💜 Auf Boosty spenden</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://ko-fi.com/qeniyt"><strong>☕ Auf Ko-fi unterstützen</strong></a>
</p>

</details>

<details>
<summary>日本語</summary>

**Rust で開発された Windows 向けオーディオミキサーです。** この README では、現在の **v3.9** と最初の **v1** を紹介します。

### バージョン

| バージョン | 説明 |
| --- | --- |
| **v3.9** | 8 つのミキサーチャンネル、4 つの出力ルート、Rust VBN ネットワークミキサーを備えた現行のフルバージョンです。 |
| **v1** | WinMM を使用した最初のバージョンです。最大 8 つの入力に対応し、同じミックスを 2 つの出力へ送れます。 |

実行ファイルとソースコードのアーカイブは [GitHub Releases](https://github.com/grtgee/Rust-Mix/releases) から入手できます。

### Rust Mix v3.9

- 8 つの入力チャンネル。それぞれ音量、ミュート、Gate、イコライザー、コンプレッサーを個別に設定できます。
- 4 つの出力ルートとマスター音量コントロール。
- 独立した 4 チャンネルの Rust VBN ネットワークミキサー。Rust VBN は独自の PCM ステレオ形式を使用し、VBAN とは互換性がなく、音声を暗号化せずに送信します。
- テーマ、ホットキー、システムトレイ操作、インターフェース音、ゲームやアニメーションを表示する小型 LCD。

設定は `%LOCALAPPDATA%\RustMix\config.json` に保存されます。ポータブル版の `rustmix-config.json` を実行ファイルと同じフォルダーに置くこともできます。

### 初代 RustMix v1

初代バージョンは Windows Multimedia（WinMM）、44.1 または 48 kHz の 16 ビット PCM 音声、ステレオ出力を使用します。1〜8 個の入力チャンネルと、同じ最終ミックスを出力する最大 2 つの出力に対応しています。各入力には音量、ミュート、Gate、イコライザー、コンプレッサーの設定があります。元のソースコードアーカイブは `RustMix-source.zip` です。v1 の設定ファイル `rustmix-settings.txt` は実行ファイルと同じ場所に置きます。

### 既知の問題：仮想オーディオケーブル

現在、仮想ケーブル機能が利用できないことを把握しています。仮想ケーブルのドライバーには有料サブスクリプションが必要ですが、今はその費用を支払えません。十分な資金が集まったらサブスクリプションを購入し、ケーブル対応を復旧する予定です。それまでも、ミキサーは Windows で利用可能なオーディオデバイスを使用できます。

### ソースコードからビルド

Windows に MSVC ツールチェーン付きの Rust と Windows SDK をインストールしてください。v3.9 は次のコマンドでビルドできます。

```powershell
cargo build --release --locked
```

v1 のソースコードアーカイブ内にある README に、専用のビルド手順が記載されています。

### プロジェクトを支援

Rust Mix が役に立ったら、こちらから開発を支援できます。

<p align="center">
  <a href="https://boosty.to/qeniyt/donate"><strong>💜 Boosty で寄付</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://ko-fi.com/qeniyt"><strong>☕ Ko-fi で支援</strong></a>
</p>

</details>

<details>
<summary>한국어</summary>

**Rust로 작성된 Windows용 오디오 믹서입니다.** 이 README에서는 현재 버전 **v3.9**와 최초 버전 **v1**을 소개합니다.

### 버전

| 버전 | 설명 |
| --- | --- |
| **v3.9** | 믹서 채널 8개, 출력 경로 4개, Rust VBN 네트워크 믹서를 갖춘 현재 정식 버전입니다. |
| **v1** | WinMM 기반 최초 버전으로, 입력을 최대 8개까지 지원하고 같은 믹스를 두 출력으로 보냅니다. |

실행 파일과 소스 코드 아카이브는 [GitHub Releases](https://github.com/grtgee/Rust-Mix/releases)에서 받을 수 있습니다.

### Rust Mix v3.9

- 입력 채널 8개. 각 채널의 볼륨, 음소거, Gate, 이퀄라이저, 컴프레서를 개별 설정할 수 있습니다.
- 출력 경로 4개와 마스터 볼륨 조절 기능.
- 별도의 4채널 Rust VBN 네트워크 믹서. Rust VBN은 자체 PCM 스테레오 형식을 사용하고 VBAN과 호환되지 않으며, 오디오를 암호화하지 않고 전송합니다.
- 테마, 단축키, 시스템 트레이 제어, 인터페이스 효과음, 게임과 애니메이션을 표시하는 작은 LCD 화면.

설정은 `%LOCALAPPDATA%\RustMix\config.json`에 저장됩니다. 휴대용 `rustmix-config.json` 파일을 실행 파일 옆에 둘 수도 있습니다.

### 최초 버전 RustMix v1

첫 버전은 Windows Multimedia(WinMM), 44.1 또는 48 kHz의 16비트 PCM 오디오와 스테레오 출력을 사용합니다. 입력 채널 1~8개와 같은 최종 믹스를 내보내는 출력 최대 2개를 지원합니다. 각 입력에는 볼륨, 음소거, Gate, 이퀄라이저, 컴프레서 조절 기능이 있습니다. 원본 소스 코드 아카이브는 `RustMix-source.zip`이며, v1 설정 파일 `rustmix-settings.txt`는 실행 파일 옆에 둡니다.

### 알려진 문제: 가상 오디오 케이블

현재 가상 케이블을 사용할 수 없다는 점을 알고 있습니다. 가상 케이블 드라이버에는 유료 구독이 필요하지만 지금은 비용을 지불하기 어렵습니다. 충분한 후원금이 모이면 구독을 결제하고 케이블 지원을 복구할 계획입니다. 그동안 믹서는 Windows에서 사용할 수 있는 오디오 장치를 계속 사용할 수 있습니다.

### 소스 코드에서 빌드하기

Windows에 MSVC 툴체인과 Windows SDK가 포함된 Rust를 설치하세요. v3.9는 다음 명령으로 빌드합니다.

```powershell
cargo build --release --locked
```

v1 소스 코드 아카이브의 README에 해당 버전의 빌드 방법이 안내되어 있습니다.

### 프로젝트 후원

Rust Mix가 유용하다면 아래 링크에서 개발을 후원할 수 있습니다.

<p align="center">
  <a href="https://boosty.to/qeniyt/donate"><strong>💜 Boosty에서 후원</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://ko-fi.com/qeniyt"><strong>☕ Ko-fi에서 후원</strong></a>
</p>

</details>

## RustMix UltraLite

**English:** RustMix UltraLite is a separate lightweight legacy build. It is an optional compact variant, not the main v3.9 release. Find `RustMixUltraLite.exe` on the [GitHub Releases page](https://github.com/grtgee/Rust-Mix/releases).

**Русский:** RustMix UltraLite — отдельная облегчённая старая сборка. Это дополнительный компактный вариант, а не основная версия v3.9. Файл `RustMixUltraLite.exe` находится на странице [GitHub Releases](https://github.com/grtgee/Rust-Mix/releases).

**Español:** RustMix UltraLite es una versión antigua y ligera independiente. Es una variante compacta opcional, no la versión principal v3.9. Puedes encontrar `RustMixUltraLite.exe` en [GitHub Releases](https://github.com/grtgee/Rust-Mix/releases).

**中文：** RustMix UltraLite 是一个独立的轻量旧版本。它是可选的精简版本，不是主要的 v3.9 版本。可在 [GitHub Releases](https://github.com/grtgee/Rust-Mix/releases) 下载 `RustMixUltraLite.exe`。

**Português:** RustMix UltraLite é uma versão antiga e leve, distribuída separadamente. É uma variante compacta opcional, não a versão principal v3.9. Encontre `RustMixUltraLite.exe` em [GitHub Releases](https://github.com/grtgee/Rust-Mix/releases).

**Deutsch:** RustMix UltraLite ist eine separate, ältere und schlanke Version. Sie ist eine optionale kompakte Variante und nicht die Hauptversion v3.9. `RustMixUltraLite.exe` findest du auf [GitHub Releases](https://github.com/grtgee/Rust-Mix/releases).

**日本語：** RustMix UltraLite は、別配布の軽量な旧ビルドです。メインの v3.9 ではなく、任意で利用できるコンパクト版です。`RustMixUltraLite.exe` は [GitHub Releases](https://github.com/grtgee/Rust-Mix/releases) から入手できます。

**한국어:** RustMix UltraLite는 별도로 제공되는 가벼운 구버전 빌드입니다. 메인 v3.9 버전이 아닌 선택형 경량 버전입니다. [GitHub Releases](https://github.com/grtgee/Rust-Mix/releases)에서 `RustMixUltraLite.exe`를 받을 수 있습니다.
