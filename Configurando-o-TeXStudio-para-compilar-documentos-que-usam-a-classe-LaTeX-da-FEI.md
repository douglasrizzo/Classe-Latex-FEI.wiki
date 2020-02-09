Se possível, [configure o `latexmk`](https://github.com/douglasrizzo/Classe-Latex-FEI/wiki/Configurando-o-latexmk-para-compilar-a-seu-trabalho-com-a-classe-da-FEI) para compilar seu documento utilizando a classe da FEI e, em seguida, configure o TeXStudio para utilizar o `latexmk` como compilador padrão.

Entre em _Options > Configure TeXstudio > Build_ e mude a opção _Default Compiler_ para _Latexmk_.

Caso queira compilar o projeto utilizando cada programa individualmente, entre em _Options > Configure TeXstudio > Build_, clique no botão _Configure_ à direita de _Default Compiler_ e escolha os seguintes programas na seguinte ordem:

* Para documentos sem índice remissivo ou lista de símbolos e abreviaturas: `PdfLaTeX + Biber + PdfLaTeX + PdfLaTeX`
* Para documentos com lista de símbolos ou abreviaturas: `PdfLaTeX + Makeglossaries + Biber + PdfLaTeX + PdfLaTeX`
* Para documentos com índice remissivo: `PdfLaTeX + Texindy + Biber + PdfLaTeX + PdfLaTeX`
* Para documentos com ambos: `PdfLaTeX + Texindy + Makeglossaries + Biber + PdfLaTeX + PdfLaTeX`

Em todos os casos: `Default Bibliography > Biber`.