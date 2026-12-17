# Primeiros acessos e arquivos

> Os trechos marcados com ✍️ são para preencher com o que realmente aconteceu.

## Nível 0 → 1: acesso remoto e leitura de arquivo

**Problema:** conectar a um servidor remoto e encontrar, em um arquivo, a credencial do próximo nível.

**Conceitos**
- SSH cria um canal criptografado para administrar uma máquina remota.
- A porta padrão é a 22, mas um serviço pode usar outra. O cliente precisa indicar qual.
- Antes de ler, é preciso saber onde se está e o que existe no diretório.

**Meu raciocínio:** ✍️ O que tentei primeiro? O que o erro ou a saída me mostrou?

**Onde travei e como destravei:** ✍️

**Ligação com SOC:** acessos por SSH geram registros de autenticação, que podem ser analisados para identificar tentativas suspeitas.

## Nível 1 → 2: nomes de arquivo especiais

**Problema:** ler um arquivo cujo nome é apenas um hífen.

**Conceitos**
- Por convenção, muitos comandos interpretam `-` sozinho como a entrada padrão, e não como um arquivo.
- Um mesmo arquivo pode ser indicado de formas diferentes. A forma escrita muda como o comando a interpreta.

**Meu raciocínio:** ✍️ O que aconteceu na primeira tentativa? Por que o terminal se comportou assim?

**Onde travei e como destravei:** ✍️

**O que levo daqui:** ✍️ Explique com suas palavras a diferença entre um argumento e um nome de arquivo.
