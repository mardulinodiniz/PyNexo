# 9. Como instalar o Git no Windows - passo a passo para iniciantes?

Este tutorial foi preparado para pessoas que nunca utilizaram o Git e querem começar a trabalhar com programação, GitHub e projetos em equipa.

## 9.1. Primeiro, o que é o Git?

Antes de instalar, precisamos de entender o que estamos a instalar.

**Git é um sistema de controlo de versões.**

Imagine que estás a desenvolver um site e tens um ficheiro chamado `index.html`.

Hoje fazes uma alteração no código. Amanhã adicionas novas funcionalidades. Depois de amanhã, percebes que a última alterção provocou um erro.

Como voltar à versão anterior?

É exatamente aqui que entra o Git!

O Git permite:

- Guardar o histórico das alterações do teu código.
- Recuperar versões anteriores.
- Trabalhar em equipe.
- Comparar alteraçõs feitas nos ficheiros.
- Criar diferentes versões de um projeto.

![Diferentes versões do project](../../images/git/primeiro1.jpg)

**Atenção:** Git e GitHub não são a mesma coisa.
<div style="display: flex; gap: 60px;">

<div>
<p style="margin-left: 60px;"><strong>Git</strong></p>

- É um software.
- Funciona no computador.
- Controla versões.
- Permite guardar histórico.
</div>

<div>
<p style="margin-left: 60px;"><strong>GitHub</strong></p>

- É uma plataforma online.
- Funciona na internet.
- Hospeda repositórios Git.
- Permite partilhar projetos. 
</div>
</div>

## 9.2. Aceder ao site oficial do Git

![aceder ao site](../../images/git/aceder.jpg)

1.	Abre o Google Chrome.
2.	Escreve o seguinte endereço:

https://git-scm.com/install/windows

3.	Vais encontrar a página oficial de instalação do Git para Windows.
4.	Clica na opção de download correspondente ao teu computador.

O site disponibiliza instaladores para Windows x64 e ARM64. A maioria dos computadores Windows comuns utiliza x64.

## 9.3. Executar o instalador 

![executar instalador](../../images/git/primeira.jpg)

Depois de terminar o download:
1.	Abre a pasta Downloads.
2.	Procura o ficheiro de instalação do Git.
3.	Clica duas vezes sobre ele.
4.	Se aparecer uma janela a pedir autorização, seleciona Sim (Yes).

Vai aparecer o assistente de instalação.

Clica em **Next** para avançar.

## 9.4. Configurar a instalação

Durante a instalação, vão aparecer várias janelas.

Vamos explicar as principais opções.

**A) Selecionar os componentes**

![selecionar os componentes](../../images/git/segunda.jpg)

Podes deixar as opções recomendadas selecionadas.

Clica em **Next**.

**B) Escolher o editor padrão**

![escolher editor padrao](../../images/git/terceira.jpg)

Aqui podes escolher o editor de texto que o Git utilizará quando precisar que escrevas mensagens.

Se utilizas o Visual Studio Code, podes selecioná-lo, caso esteja disponível na lista.

**C) Nome da branch inicial**

![nome da branch](../../images/git/quarta.jpg)

Seleciona:

`Override the default branch name`

E escreve:

`main`

Isto fará com que os novos repositórios criados por ti utilizem main como nome inicial da branch.

**D) PATH Environment**

![path](../../images/git/quinta.jpg)

Esta etapa é importante!

Seleciona:

**Git from the command line and also from 3rd-party software**

Esta opção permite utilizar o Git:

- No CMD.
- No PowerShell.
- No terminal do VS Code.

**E) Restantes configurações**

Nas restantes janelas, podes manter as opções recomendadas pelo instalador.

Clica em **Next** até aparecer a opção **Install**.

![restantes](../../images/git/sexta.jpg)

Clica em **Install** e aguarda.

Quando terminar, clica em **Finish**.

## 9.5. Verificar se o Git foi instalado correctamente

Agora vamos testar a instalação.

1.	Pressiona Windows + R.
2.	Escreve cmd.
3.	Pressiona Enter.

Vai abrir o Prompt de Comando.

![cmd](../../images/git/setima.jpg)

Escreve o seguinte comando:

`git --version`

Pressiona Enter.

Se aparecer algo semelhante a:

`git version 2.56.1`
Instalação concluída!

Isso significa que o Git está instalado e disponível no terminal.

## 9.6. Configurar o Git pela primeira vez

Agora precisamos dizer ao Git quem somos.

O Git utiliza o nome e o email para identificar o autor das alterações guardadas no histórico do projeto.

No CMD, escreve:

**Configurar o nome:**

`git config --global user.name "O Teu Nome"`

**Configurar o email:**

`git config --global user.email "teuemail@example.com"`

Substitui os exemplos pelo teu nome e pelo email que pretendes utilizar.

**Verificar as configurações:**

`git config --list`

Deverás encontrar o teu nome e email na lista.

First-Time Git Setup

## 9.7. Abrir o Git no Visual Studio Code

![abrir o git](../../images/git/oitava.jpg)

Se utilizas o VS Code:

1.	Abre o Visual Studio Code.
2.	Abre uma pasta de um projeto.
3.	No menu superior, seleciona **Terminal**.
4.	Clica em **New Terminal**.

Podes também utilizar o atalho:

`Ctrl + Shift + '`

No terminal, executa:

`git --version`

Se aparecer a versão, está tudo a funcionar!

## 9.8. Primeiro exercício prático

Agora que instalámos o Git, vamos fazer uma pequena experiência.

Cria uma pasta chamada:

`MeuPrimeiroProjeto`

Dentro dela, cria um ficheiro chamado:

`index.html`

Abre o terminal nessa pasta e executa os seguintes comandos, um de cada vez:

**1. Inicializar um repositório Git**

`git init`

O que acontece? O Git começa a controlar as versões dos ficheiros dessa pasta.

**2. Verificar o estado do projeto**

`git status`

**3. Adicionar os ficheiros à área de preparação**

`git add .`

**4. Guardar a primeira versão**

`git commit -m "Primeiro commit"`

Parabéns! Acabaste de criar o teu primeiro commit.
