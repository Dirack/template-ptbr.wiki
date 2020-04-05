## Como contribuir com este projeto?

A seguir a descrição detalhada do passo-a-passo para contribuir com este projeto:

**1. Crie uma issue para a sua modificação**

A forma mais fácil de contribuir com este projeto é através de sugestões de modificações nas issues. 
Na aba issues você terá a opção de 4 templates de modificações: Feature request (Para solicitar uma nova funcionalidade), Documentation (Para solicitar documentação em arquivos README, exemplos de uso, wikis e outros), Bug report (Para reportar bugs) e Test requests (Para solicitar testes automatizados de alguma funcionalidade).

Escolha um template e preencha a descrição da sua solicitação. Não é necessário apagar os títulos em negrito dos templates de issues. Seja o mais claro possível, e aproveite para descrever bem a sua solicitação, utilize imagens e trechos de código se for preciso.

Se a sua contribuição será referente à solução de uma issue que já existe no repositório, ignore este passo.

**2. Faça o _fork_ do projeto em <https://github.com/Dirack/<TEMPLATE>/fork>**

Se você quiser contribuir incorporando as suas próprias alterações a este projeto, faça um fork para a sua conta no github e leia a Licença de uso.

Este projeto é de código aberto e distribuído sob a lincença GPL3. Ao fazer o fork você automaticamente
concorda com os termos dispostos nesta Licença de uso.

**3. Crie uma _branch_ para sua modificação.**

No seu fork do projeto crie uma nova branch com um nome que faça referência à issue que voce criou no passo 1, da seguinte maneira (ID é o número da issue): 

- Se a issue que você criou é uma _Feature request_, o nome da branch será 'feature/issue/ID' 
- Se a issue que você criou é uma _Documentation request_, o nome da branch será 'documentation/issue/ID' 
- Se a issue que você criou é uma _Test request_, o nome da branch será 'test/issue/ID' 
- Se a issue que você criou é uma _Bug report_, o nome da branch será 'hotfix/issue/ID' 

Adicione cabeçalhos aos seus códigos fonte ou modifique os cabeçalhos já existentes seguindo o template
abaixo:

```sh
#!/bin/bash
#
# nomeDoPrograma (Shell Script)
#
# Dependências: -lynx. Utilize 'sudo apt-get install lynx' para instalar.
#
# Objetivo: Baixar arquivos SConstruct da página do MADAGASCAR para a pasta atual
# no formato correto do SConstruct.
# 
# Site: http://www.dirackslouge.online
#
# Versão 1.0
#
# Programador: Rodolfo A. C. Neves 30/06/2019
# 
# Email (Manutenção): rodolfo_profissional@hotmail.com
# 
# Licença: GPL-3.0 <https://www.gnu.org/licenses/gpl-3.0.txt>.
```

**3. Faça o _commit_ com uma mensagem clara (título de no máximo 50 caracteres e dois parágrafos de texto).**

O histórico de commits é tão importante para este repositório quanto o conteúdo de suas modificações. O padrão
Aqui utilizado é de mensagens de commit com o título de no máximo 50 caracteres e um a dois parágrafos descrevendo cada modificação. _Pull Requests_ com histórico de commits insuficiente serão rejeitados.
Faça referências a outros commits e issues se for necessário.

Se a modificação for muito pequena (como o valor de uma variável, ou uma linha de código) o commit poderá ter
apenas o título da mensagem de commit. Porém, para modificações mais significativas os commits devem ter
título e mensagens como descrito no parágrafo anterior.

Evite comentar o código para explicar a lógica de suas modificações, isto pode ser feito
nas mensagens de commit mais extensivamente. Se a sua explicação for muito longa (mais de dois parágrafos),
é melhor dividir as alterações em mais commits com mensagens mais claras e curtas.

Utilize nomes de variáveis e funções claros e com contexto, em camelCase para funções
e caixa alta para variáveis.
Exemplo, 'ARQUIVO_TEMP' é melhor que 'TMP', ou 'NOME_USUARIO' é melhor que 'NOME'.
E 'formataNomeDiretorio' é melhor que 'fmtdir'.

A seguir um exemplo de commit padronizado:

```
Programa morse - enviar email pelo terminal

Morse utiliza o sendemail para enviar emails através do terminal. Sua
interface é baseada em Dialog, um programa que gera caixas de diálogo
interativas na tela do terminal.
```

**4. Faça o _Push_ das suas modificações no seu repositório.**

Basta utilizar o comando a seguir:

```sh
~$ git push origin master
```

**5. Crie um novo _Pull Request_ com uma descrição clara de suas modificações.**

O seu Pull Request deve ter uma descrição mais detalhada das modificações e do propósito delas,
utilize imagens e trechos de código para detalhar a sua contribuição sempre que possível.

Acrescentar exemplos de uso e testes ao seu Pull Request aumenta a probabilidade de aceitação.
Não esqueça de documentar estes testes e exemplos em arquivos README e agrupá-los em um diretório
separado.
