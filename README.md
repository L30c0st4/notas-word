# Notas e Tarefas (suplemento para Word)

Painel lateral no Word para escrever notas e gerir uma lista de tarefas.

## Instalar

Descarregue o `manifest.xml` deste repositório (abra o ficheiro e carregue em **Download raw file**).

### Mac
1. Abra o Word uma vez e feche-o (Cmd + Q).
2. No Finder, carregue em Cmd + Shift + G e abra `~/Library/Containers/com.microsoft.Word/Data/Documents`
3. Se não existir, crie a pasta `wef` (Cmd + Shift + N).
4. Copie o `manifest.xml` para dentro de `wef`.
5. Abra o Word e um documento: **Base > Suplementos > Notas e Tarefas**.

### Word na Web
1. Abra um documento: **Base > Suplementos > Mais Definições**.
2. **Carregar o Meu Suplemento**, escolha o `manifest.xml` e carregue em **Carregar**.

### Windows
1. Crie uma pasta, coloque lá o `manifest.xml` e partilhe-a (Propriedades > Partilha). Copie o caminho de rede.
2. No Word: Ficheiro > Opções > Centro de Fidedignidade > Definições > Catálogos de Suplementos Fidedignos. Adicione o caminho, marque **Mostrar no Menu** e reabra o Word.
3. **Base > Suplementos > Avançadas > Pasta Partilhada > Notas e Tarefas**.

Os nomes dos menus podem variar com a versão do Word.

## Onde ficam os dados
- **Deste documento:** dentro do ficheiro Word (guarde o documento). Quem receber o ficheiro pode aceder-lhes.
- **Gerais:** apenas no seu computador ou navegador. Não sincronizam e podem perder-se se limpar a cache.
