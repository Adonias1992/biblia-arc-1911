# Bíblia ARC 1911

Canal de conteúdo do app Android de Adonias Nascimento.

**[Página oficial de download para Android](https://adonias1992.github.io/biblia-arc-1911/)**

A página usa o arquivo `Biblia-ARC-1911.apk` na raiz. Ao publicar uma nova versão nativa, atualize esse arquivo e a versão informada em `index.html` no mesmo commit. O endereço para compartilhar permanece o mesmo. Atualizações de texto ou interface não exigem trocar o APK publicado.

## Fonte do texto

*João Ferreira d’Almeida, A Biblia Sagrada, Contendo o Velho e o Novo Testamento, Edição Revista e Corrigida*, Lisboa, 1911. Texto de leitura com grafia histórica, sem notas e referências de rodapé, baseado na [transcrição digital n.º 62383](https://www.gutenberg.org/ebooks/62383), produzida por Júlio Reis, abi278, Sergio Queiroz e Online Distributed Proofreading Team. A edição de 1911 não é a ARC 2009.

A edição de conteúdo 1 preserva a grafia original. A edição de conteúdo 2 usa ortografia atualizada, com base no [texto de 1911 preparado pelo Netmundi](https://www.netmundi.org/home/biblia-almeida-pdf/) e conferido estruturalmente com a transcrição histórica. Não é a revisão ARC 2009.

## Atualizações

`version.json` aponta para `biblia-v<N>.json` por número de versão e contém a soma SHA-256 do arquivo. Publique uma nova cópia numerada e o manifesto juntos; não altere edições já numeradas. O app confere a integridade e a estrutura dos 66 livros antes de trocar a cópia offline. Esse canal de texto não substitui o próprio APK.

## Interface (app 1.1.0 ou mais recente)

`interface-version.json` indica a edição da interface. Publique primeiro o pacote assinado `interface-v<N>.json`, depois atualize o manifesto. O pacote pode alterar HTML, CSS e JavaScript das telas, mas não o motor Android. O aplicativo verifica a assinatura antes de ativar o pacote, armazena os arquivos localmente e mantém uma interface de fábrica para recuperação. Não publique chaves privadas. Favoritos e preferências ficam no aparelho.
