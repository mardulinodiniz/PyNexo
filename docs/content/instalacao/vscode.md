# 8. Instalação e configuração do Visual Studio Code

À medida que avanças na programação, os teus códigos começam a crescer, os projectos passam a ter vários ficheiros e a necessidade de organizar melhor o trabalho torna-se cada vez maior.

É por isso que vamos conhecer o **Visual Studio Code (VS Code)**.

## 8.1. O que é o Visual Studio Code?

O Visual Studio Code é um editor de código desenvolvido pela Microsoft, utilizado por programadores para escrever, editar, organizar e executar código-fonte.

Ao contrário de um editor de texto convencional, o VS Code oferece funcionalidades que facilitam o desenvolvimento de software, como:

- **Realce de sintaxe:** apresenta diferentes cores para palavras reservadas, variáveis, funções e outros elementos do código.
- **Autocompletar:** sugere comandos e completa instruções enquanto escreves.
- **Identificação de erros:** ajuda a identificar problemas no código.
- **Extensões:** permite adicionar funcionalidades para diferentes linguagens de programação.
- **Terminal integrado:** permite executar comandos sem sair do editor.
- **Organização de projectos:** facilita o trabalho com vários ficheiros e pastas.

Embora seja tecnicamente um editor de código, com as extensões adequadas pode oferecer muitas funcionalidades de um ambiente de desenvolvimento integrado (IDE).

## 8.2. Fazer o download do Visual Studio Code

Primeiro, precisamos de descarregar o instalador.

![Página Oficial de download do Vscode](../../images/vscode/download.png)

1. Abre o navegador de internet.
2. Acede ao site oficial do Visual Studio Code.
3. Localiza a opção de download para Windows.
4. Descarrega a versão adequada ao teu computador.
|
**Link oficial de download:**

[Descarregar Visual Studio Code para Windows](https://code.visualstudio.com/download)



### Qual versão devo descarregar?

Na página de download, encontrarás diferentes opções:

| Versão           | Finalidade                                                   |
| ---------------- | ------------------------------------------------------------ |
| User Installer   | Instala o VS Code apenas para o teu utilizador.              |
| System Installer | Instala o VS Code para todos os utilizadores do computador.  |
| ZIP              | Permite utilizar o programa sem uma instalação convencional. |

**Recomendação:** para quem está a começar, a opção User Installer é a mais indicada. Normalmente não exige permissões de administrador e facilita as actualizações.

Se o teu computador utiliza Windows de 64 bits com processador Intel ou AMD, escolhe a versão **x64**. Se utiliza arquitectura ARM64, escolhe essa versão.

## 8.3. Instalar o Visual Studio Code no Windows

Depois de terminar o download, localiza o ficheiro de instalação na pasta Transferências (Downloads).

Segue os passos:

**Passo 1 – Executar o instalador**

Abre o ficheiro descarregado, normalmente com um nome semelhante a `VSCodeUserSetup-x64.exe`.

**Passo 2 – Aceitar o contrato**

Lê os termos de utilização e selecciona a opção para aceitar o contrato de licença. Clica em Next.

![concordar com os termos de uso](../../images/vscode/concordar.png)

**Passo 3 – Escolher a localização**

O instalador apresentará a pasta onde o programa será instalado. Podes manter a localização predefinida e continuar.

**Passo 4 – Seleccionar tarefas adicionais**

![marcar as opcoes necessarias](../../images/vscode/iconetrabalho.png)

Se estas opções estiverem disponíveis, recomenda-se activar:

- Add to PATH: permite executar o VS Code através do terminal.
- Add "Open with Code" action to Windows Explorer file context menu: permite abrir ficheiros com o VS Code através do menu de contexto.
- Add "Open with Code" action to Windows Explorer directory context menu: permite abrir pastas directamente no VS Code.

**Passo 5 – Instalar**

![instalar o vscode](../../images/vscode/instralar.png)

Clica em Install e aguarda até que o processo termine.

**Passo 6 – Concluir**

Quando a instalação terminar, selecciona Finish para abrir o Visual Studio Code.

Parabéns! Já tens o editor instalado no teu computador.

![concluir a instalacao](../../images/vscode/concluir.png)

## 8.4. Conhecer o ambiente do VS Code

Ao abrir o programa pela primeira vez, encontrarás uma interface com diferentes áreas.



Algumas áreas importantes são:

- **Explorer:** permite visualizar e organizar os ficheiros e pastas do projecto.
- **Search:** permite procurar palavras e conteúdos nos ficheiros.
- **Source Control:** permite gerir alterações e trabalhar com Git.
- **Run and Debug:** permite executar e depurar programas.
- **Extensions:** permite instalar funcionalidades adicionais.
- **Editor:** é a área principal onde escreves e editas o código.
- **Terminal:** permite executar comandos directamente no VS Code.

## 8.5. Instalar a extensão Python

O VS Code, por si só, não inclui todas as funcionalidades necessárias para trabalhar confortavelmente com Python.

Para isso, precisamos de instalar uma extensão.

Mas afinal, o que é uma extensão?

Uma extensão é um componente adicional que instala no editor para acrescentar funcionalidades que não estão disponíveis ou não estão totalmente integradas na instalação inicial.

Neste caso, vamos instalar a extensão oficial Python, desenvolvida pela Microsoft.

**Link oficial:**

[Instalar extensão Python – Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=ms-python.python)

### Como instalar?

1. Abre o Visual Studio Code.
2. Na barra lateral esquerda, localiza o ícone Extensions.
3. Clica nele.
4. Na caixa de pesquisa, escreve `Python`.
5. Localiza a extensão Python, desenvolvida pela Microsoft.
6. Clica em Install.

![instalar a extensao python](../../images/vscode/instalarpython.png)

A extensão disponibiliza funcionalidades como sugestões de código, execução, depuração e integração com diferentes ambientes Python.

**Atenção:** instalar a extensão Python não significa instalar novamente a linguagem Python. O interpretador já foi instalado anteriormente. A extensão permite que o VS Code trabalhe com essa instalação.

## 8.6. Seleccionar o interpretador Python

Agora precisamos de estabelecer a ligação entre o VS Code e o Python que instalaste anteriormente.

Lembra-te: o interpretador é o programa responsável por executar o código Python.

Para seleccioná-lo:

1. Pressiona `Ctrl + Shift + P`.
2. Na caixa de pesquisa, escreve `Python: Select Interpreter`.
3. Selecciona essa opção.
4. Escolhe a versão do Python instalada no teu computador.



Se aparecerem várias versões, escolhe aquela que corresponde à instalação que pretendes utilizar.

Se não aparecer nenhuma versão, confirma se o Python foi instalado correctamente e reinicia o VS Code.

## 8.7. Criar o teu primeiro ficheiro Python no VS Code

Chegou o momento de colocar em prática aquilo que aprendeste.

**Passo 1 – Criar uma pasta para o projecto**

No teu computador, cria uma pasta chamada:

`MeuPrimeiroProjeto`

**Passo 2 – Abrir a pasta no VS Code**

![abrir pasta no vscode](../../images/vscode/abrirPasta.png)

No VS Code, acede a:

`File → Open Folder`

Localiza a pasta que acabaste de criar e abre-a.

**Passo 3 – Criar um ficheiro Python**

![criar primeiro programa](../../images/vscode/nomePrimeiroProgama.png)

No Explorer, clica no ícone New File e atribui o seguinte nome:

`primeiroPrograma.py`



**Passo 4 – Escrever o código**

Dentro do ficheiro, escreve:

```
print("Olá, mundo!")
print("Este é o meu primeiro programa no VS Code.")
```

**Passo 5 – Guardar o ficheiro**

Pressiona `Ctrl + S` para guardar as alterações.

## 8.8. Executar o programa

Agora que já escreveste e guardaste o código, vamos executá-lo.

Existem diferentes maneiras de executar um programa Python no VS Code.

Uma das mais simples é:

1. Clica com o botão direito dentro do ficheiro.
2. Selecciona Run Python File in Terminal.
3. Observa o resultado apresentado no terminal integrado.

Deverás obter:

```
Olá, mundo!
Este é o meu primeiro programa no VS Code.
```

![escrever o codigo](../../images/vscode/olamundo.png)

Parabéns! Acabaste de executar o teu primeiro programa Python utilizando o Visual Studio Code.

## 8.9. O que aprendeste?

Ao longo desta etapa, aprendeste a:

- Descarregar e instalar o Visual Studio Code.
- Conhecer as principais áreas da sua interface.
- Instalar a extensão Python.
- Seleccionar o interpretador Python.
- Criar ficheiros com a extensão `.py`.
- Escrever e executar programas dentro do editor.

## 8.10. Desafio prático

Agora é a tua vez de experimentar!

Cria um novo ficheiro chamado `apresentacao.py` e escreve um programa que apresente as seguintes informações:

- O teu nome;
- A tua idade;
- A linguagem de programação que estás a aprender;
- O teu principal objectivo na programação.

Utiliza a função `print()` para apresentar cada informação numa linha diferente.

**Não te esqueças:** guarda o ficheiro e executa o programa para verificar o resultado.

# 8.11. Instalação do Visual Studio Code concluída!

Concluíste a instalação do Visual Studio Code no teu computador.

Agora já tens ferramenta que te permite escrever, editar, organizar e executar os teus programas de forma mais prática e profissinal.

## O próximo passo: Instalar o Git

À  medida que começares a desenvolver projetos, vais precisar de uma ferramenta que te permita controlar as alterações feitas no teu código, acompanhar diferentes versões dos teus projetos e colaborar com outros programadores.

É aqui que entra o **Git**

O Git é um sistema de controlo de versões que permite registar alterações, recuperar versões anteriores e trabalhar em equipe de forma organizada.

Para continuares a preparar o teu ambiente de desenvolvimento, segue o nosso próximo tutorial:

[Clica aqui para aprender a instalar o Git no Windows](git.md)