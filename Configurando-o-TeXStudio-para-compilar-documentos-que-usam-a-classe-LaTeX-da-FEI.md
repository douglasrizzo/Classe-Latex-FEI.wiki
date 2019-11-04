Entre em `Options > Configure TeXstudio > Build` e mude as seguintes opções:

* Para documentos sem índice remissivo ou lista de símbolos e abreviaturas: `Default Compiler > PdfLaTeX + Biber + PdfLaTeX + PdfLaTeX`
* Para documentos com lista de símbolos ou abreviaturas: `Default Compiler > PdfLaTeX + Makeglossaries + Biber + PdfLaTeX + PdfLaTeX`
* Para documentos com índice remissivo: `Default Compiler > PdfLaTeX + Texindy + Biber + PdfLaTeX + PdfLaTeX`
* Para documentos com ambos: `Default Compiler > PdfLaTeX + Texindy + Makeglossaries + Biber + PdfLaTeX + PdfLaTeX`

Em todos os casos: `Default Bibliography > Biber`.