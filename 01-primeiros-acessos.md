# Primeiros acessos e arquivos

## Nível 0 → 1: acesso remoto e leitura de arquivo

**Problema:** conectar a um servidor remoto e encontrar, em um arquivo, a credencial do próximo nível.

**Conceitos**
- SSH cria um canal criptografado para administrar uma máquina remota.
- A porta padrão é a 22, mas um serviço pode usar outra. O cliente precisa indicar qual.
- `ls` lista os arquivos e diretórios presentes no local atual.
- `cat` permite visualizar o conteúdo de um arquivo diretamente no terminal.
- É importante entender a diferença entre navegar por diretórios e ler arquivos.

**Meu raciocínio:** Após conectar ao servidor, utilizei `ls` para verificar o que havia no diretório atual. O terminal retornou um arquivo chamado `README`. A partir daí, precisei descobrir como visualizar seu conteúdo, pois inicialmente tive dúvida sobre como acessar um arquivo pelo terminal.

**Onde travei e como destravei:** Minha primeira dificuldade foi entender como abrir o arquivo encontrado. Percebi que não precisava entrar nele como faria com um diretório, mas utilizar um comando específico para ler seu conteúdo. Depois, também tive dificuldade para copiar a credencial exibida na máquina virtual e utilizá-la na próxima conexão.

**Ligação com SOC:** acessos por SSH geram registros de autenticação, que podem ser analisados para identificar tentativas suspeitas, falhas repetidas de login e conexões inesperadas.

## N
