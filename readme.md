# Github

Arquivo da aula de Git e Github

[Acesse o meu LinkedIn](https://www.linkedin.com/in/pedro-emanuel-8a6581379)

O comando "git diff" mostra as diferenças linha a linha entre dois estados de um repositório, o que foi adicionado e o que foi removido.
O "git diff --name-only" mostra apenas o nome do arquivo que foi modificado.

O comando "git checkout 'nome do arquivo'" retorna o arquivo antes da modificação feita.

O comando "git reset HEAD 'nome do arquivo'" remove arquivos do stage sem apagar as alterações feitas nos arquivos locais.
O comando "git reset soft --soft 'hash'" volta um commit mas mantém as mudanças do stage, volta com o "git add" pronto pro commit, pode ser utilizado após um commit.
O comando "git reset --mixed 'hash'" limpa o stage e mantém os arquivos, volta pronto para fazer o "git add", pode ser utilizado após um commit.
O comando "git reset --hard 'hash'" limpa o stage e descarta as alterações dos arquivos, voltando tudo para o estado do commit indicado, pode ser utilizado após um commit.
