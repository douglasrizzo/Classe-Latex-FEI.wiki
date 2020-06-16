# FAQ para usuários

## Aviso aos transeuntes

A classe LaTeX da FEI **não é uma criação oficial da instituição**. Ela foi criada de forma independente por um aluno de pós-graduação que teve a infelicidade de querer aprender LaTeX ao mesmo tempo em que fazia seu mestrado. Utilizar a classe da FEI não garante a aceitação automática do trabalho pela biblioteca. Mesmo usando a classe, é preciso tomar alguns cuidados com relação a como o trabalho é escrito. A maioria desses cuidados são mencionados no [manual da classe](http://mirrors.ctan.org/macros/latex/contrib/fei/fei.pdf).

Apesar disso, a classe foi feita com a ajuda das bibliotecárias da instituição e consultando as correções de diversos trabalhos acadêmicos, o que resultou num índice de rejeição de trabalhos (devido a problemas de formatação) reduzido.

## Instalando o LaTeX

* No Windows: [MikTeX](https://miktex.org/)
* No Mac: [MacTeX](https://www.tug.org/mactex/)
* No Linux: TeX Live (eu recomendo o uso deste [instalador via internet](https://tug.org/texlive/acquire-netinstall.html))

### Encontrando a classe da FEI após instalar o LaTeX

**Usuários de Windows/Mac:** o gerenciador de pacotes do MikTeX chama-se Package Manager. No MacTeX, ele se chama TeX Live Utility. Abram este programa, procurem pela classe da FEI (chamada fei) e instalem-na.

**Usuários de Linux:** não instalem o TeX Live pelos repositórios oficiais da sua distribuição (i.e. usando `apt-get`, `yum`, `pacman` ou afins), pois estas versões não permitem que os pacotes sejam atualizados individualmente. Usuários de Ubuntu e derivados, usem [este script](https://github.com/scottkosty/install-tl-ubuntu) que instala o TeX Live direto dos mirrors do CTAN. Depois, encontrem o aplicativo TeX Live Manager no seu computador (nos menus do sistema ou através do comando sudo tlmgr --gui) e instalem a classe da FEI e suas dependências por ali. Usuários de outras distribuições, vejam a recomendação do instalador via internet acima.

Depois de instalada a classe da FEI, um template é disponibilizado na página do [CTAN](http://mirrors.ctan.org/macros/latex/contrib/fei/fei-template.tex) (para a versão estável da classe) ou no [GitHub](https://github.com/douglasrizzo/Classe-Latex-FEI/blob/master/fei-template.tex) (para a versão mais recente). Esse template deve ajudar a todos a iniciarem seus trabalhos.

## Dúvidas gerais

Em caso de dúvidas de LaTeX, a [wiki de LaTeX no WikiBooks](https://en.wikibooks.org/wiki/LaTeX) é uma ótima referência para comandos gerais (alíneas, figuras, equações, tabelas etc).
Em caso de super-dúvidas de LaTeX, procure no [TeX StackExchange](https://tex.stackexchange.com/). Sua pergunta pode já ter sido feita (e respondida) por outro guerreiro que trilhou o mesmo caminho.
Em caso de dúvidas sobre as normas de formatação da biblioteca, consulte os [guias de formatação da faculdade](https://portal.fei.edu.br/Pagina/biblioteca).

## Dúvidas com relação ao uso da classe da FEI

Primeiro, [consulte o manual](http://mirrors.ctan.org/macros/latex/contrib/fei/fei.pdf). Ele cobre muitas coisas, é maior que minha própria dissertação. Caso isso não resolva o problema, você pode tentar perguntar no [Google Groups](https://groups.google.com/forum/#!forum/grupo-latex-fei) ou mandar um e-mail para mim. Os issues do GitHub são reservados para reportar problemas na classe.

## Dúvidas relacionadas a citações e referências

**A classe da FEI não usa BibTeX.** Ela usa uma ferramenta parecida, mas mais poderosa, chamada [Biber](http://biblatex-biber.sourceforge.net/). Essa dica deve resolver a maioria dos problemas.
Para exemplos de comandos de citações disponíveis (`\cite`, `\textcite`, `\apud`, `\textapud` etc), consulte a documentação do [biblatex-abnt](https://www.ctan.org/pkg/biblatex-abnt), o pacote usado pela classe da FEI para formatar citações e referências de acordo com as normas da ABNT. 

## Dúvidas relacionadas ao uso de listas de símbolos, abreviaturas e índice remissivo

Se você chegou até aqui, saiba que o pacote de listas de símbolos e abreviaturas chama-se glossaries e ele possui como dependência a linguagem Perl (que não vem instalada por padrão no Windows e precisa ser baixada [aqui](http://strawberryperl.com/)). O processo de compilação de um documento desses é diferente e muitos editores de LaTeX não realizam todos os passos automaticamente clicando-se na seta verde de Compilar. O que nos traz à próxima sessão.

## Editores de texto para LaTeX

A classe da FEI segue alguns passos específicos para a compilação de um documento completo. Existem editores de texto que automatizam estes passos erroneamente ou que são difíceis para configurar. Minha recomendação é usar o [TeXStudio](https://www.texstudio.org/), um editor multiplataforma. Aprenda a configurá-lo [aqui](https://github.com/douglasrizzo/Classe-Latex-FEI/wiki/Configurando-o-TeXStudio-para-compilar-documentos-que-usam-a-classe-LaTeX-da-FEI).

Também é possível usar um editor de textos qualquer, como o vim, gedit, bloco de notas ou [Visual Studio Code](https://code.visualstudio.com/) e compilar o documento pelo terminal, usando um Makefile (exemplo [aqui](https://github.com/douglasrizzo/Classe-Latex-FEI/wiki/Exemplo-de-Makefile-para-compilar-um-documento)) ou o programa latexmk (exemplo de como configurar o latexmk [aqui](https://github.com/douglasrizzo/Classe-Latex-FEI/wiki/Compilando-a-classe-da-FEI-com-o-latexmk)).