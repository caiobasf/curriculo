# Currículo

Meu currículo em LaTeX, em português e em inglês.

```
pt-br/curriculo.tex   versão em português
en/resume.tex         versão em inglês
```

Cada pasta tem o `.tex` e o PDF já compilado.

## Compilar

Precisa de uma distribuição LaTeX. Eu uso MiKTeX no Windows, que baixa os pacotes que faltam na primeira compilação.

```
cd pt-br
pdflatex curriculo.tex
pdflatex curriculo.tex
```

Rode duas vezes: a segunda passada acerta os marcadores do PDF. Para a versão em inglês, é o mesmo comando em `en/` com `resume.tex`.

Os arquivos temporários (`.aux`, `.log`, `.out`) estão no `.gitignore`.

## Pacotes

`charter` (fonte), `titlesec`, `enumitem`, `fancyhdr`, `hyperref`, `tabularx`, `babel` e `glyphtounicode`. Esse último deixa o texto do PDF legível para sistemas de triagem (ATS).

## Origem e licença

O modelo é baseado no [sb2nov/resume](https://github.com/sb2nov/resume) e na versão do Jake Ryan. Troquei a fonte e o conteúdo. Licença MIT, igual à do modelo.
