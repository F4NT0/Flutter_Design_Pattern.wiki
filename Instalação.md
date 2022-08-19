# Como instalar o Flutter

* [Windows](#windows)
* [Linux](#linux)
* [MacOSX](#macosx)

---

## Windows


### Baixando o Android Studio

* Tenha o GIT instalado em seu computador
* Acesse o Link para fazer download do android studio: [**Download**⬇️](https://developer.android.com/studio/?hl=pt-pt)
* Após baixado, siga a instalação padrão clicando em Next até chegar no Install
* Após instalado, vai seguindo em next até a parte das licenças:

<img src="https://github.com/F4NT0/Flutter_Design_Pattern/wiki/images\licencas_android.png">

* Deixe ele instalar todos os componentes necessários

<img src="https://github.com/F4NT0/Flutter_Design_Pattern/wiki/images\instalando_componentes.png">

* Depois de instalado tudo ele chega nessa tela inicial

<img src="https://github.com/F4NT0/Flutter_Design_Pattern/wiki/images\pagina_inicial.png">


### Baixando o SDK do Flutter e configurando o Path

Baixe o SDK estável mais recente, pelo site [**Oficial**](https://docs.flutter.dev/get-started/install/windows#get-the-flutter-sdk)

Para nosso projeto iremos utilizar esta versão: [**Download**⬇️](https://storage.googleapis.com/flutter_infra_release/releases/stable/windows/flutter_windows_3.0.5-stable.zip)

extraia os dados do .zip e coloque na seguinte localização: **C:\src\flutter**

caso não tenha o diretório src, crie como abaixo

extraia tudo do .zip com o nome da pasta como flutter.

<img src="https://github.com/F4NT0/Flutter_Design_Pattern/wiki/images\criando_src.png">

Acesse as variaveis de sistemas

<img src="https://github.com/F4NT0/Flutter_Design_Pattern/wiki/images\editar_variaveis_find.png">

<img src="https://github.com/F4NT0/Flutter_Design_Pattern/wiki/images\acessar_variaveis_ambiente.png">

<img src="https://github.com/F4NT0/Flutter_Design_Pattern/wiki/images\editando_path.png">

<img src="https://github.com/F4NT0/Flutter_Design_Pattern/wiki/images\variaveis_clique.png">

Coloque no path o caminho do bin do android studio, do Flutter e do dart que vem junto com Flutter.

<img src="https://github.com/F4NT0/Flutter_Design_Pattern/wiki/images\colocando_variavel_path_flutter.png">

Coloque também nas variáveis do sistema o Flutter

<img src="https://github.com/F4NT0/Flutter_Design_Pattern/wiki/images\colocando_variavel_path_sistema_flutter.png">

Reinicie o Windows

### Rodando o Flutter doctor

Flutter doctor serve para instalar os dados que faltam para rodar o flutter.

Abra um console direto na pasta do Flutter no **C:\src**

Rode o comando do [**Flutter Doctor**]()

Deve aparecer essas informações:

<img src="https://github.com/F4NT0/Flutter_Design_Pattern/wiki/images\console_flutter_doctor.png">

Na imagem acima diz que falta instalar o Google Chrome para desenvolvimento web, visual studio para desenvolvimento no windows e o android sdk

### Instalando Visual Studio

