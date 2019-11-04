Salve o arquivo abaixo em um arquivo com o nome `latexmkrc` junto com seu documento para compilar corretamente um documento que utiliza a classe LaTeX da FEI utilizando o programa `latexmk`.

```
add_cus_dep('glo', 'gls', 0, 'run_makeglossaries');
add_cus_dep('acn', 'acr', 0, 'run_makeglossaries');
add_cus_dep('idx', 'ind', 0, 'texindy');

$makeindex = 'texindy %O -o %D %S';

sub run_makeglossaries {
  if ( $silent ) {
    system "makeglossaries -q '$_[0]'";
  }
  else {
    system "makeglossaries '$_[0]'";
  };
}

sub texindy{
    system("texindy \"$_[0].idx\"");
}

push @generated_exts, 'glo', 'gls', 'glg';
push @generated_exts, 'acn', 'acr', 'alg';
push @generated_exts, 'slg', 'slo', 'sls';
push @generated_exts, 'bbl', 'loa', 'ins', 'loe', 'mw', 'run.xml', 'xdy';

####### Overleaf's site-wide latexmkrc rules
####### PREFER FEI's OWN TREATMENT OF GLOSSARIES
# support for the glossaries package:
#add_cus_dep('glo', 'gls', 0, 'makeglossaries');
#add_cus_dep('acn', 'acr', 0, 'makeglossaries');
#sub makeglossaries {
#  system("makeglossaries \"$_[0]\"");
#}

# support for the nomencl package:
add_cus_dep('nlo', 'nls', 0, 'makenlo2nls');
sub makenlo2nls {
  system("makeindex -s nomencl.ist -o \"$_[0].nls\" \"$_[0].nlo\"");
}

# from the documentation for V. 2.03 of asymptote:
sub asy {return system("asy \"$_[0]\"");}
add_cus_dep("asy","eps",0,"asy");
add_cus_dep("asy","pdf",0,"asy");
add_cus_dep("asy","tex",0,"asy");

# metapost rule from http://tex.stackexchange.com/questions/37134
add_cus_dep('mp', '1', 0, 'mpost');
sub mpost {
  my $file = $_[0];
  my ($name, $path) = fileparse($file);
  pushd($path);
  my $return = system "mpost $name";
  popd();
  return $return;
}
```