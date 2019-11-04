```
NAME = documento

$(NAME).pdf: $(NAME).dtx
	pdflatex -recorder -interaction=nonstopmode $(NAME).tex
	biber $(NAME).bcf
	texindy $(NAME).idx
	makeglossaries $(NAME)
	pdflatex -recorder -interaction=nonstopmode $(NAME).tex
	pdflatex -recorder -interaction=nonstopmode $(NAME).tex
```