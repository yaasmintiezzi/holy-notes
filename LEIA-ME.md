# Holy Notes

App para guardar devocionais, palavra da célula e GC, discipulado, culto e orações.
Os registros ficam salvos no próprio celular. Use "Salvar backup" na tela inicial de vez em quando.

## Como colocar no ar (GitHub Pages)
1. Entre em github.com e clique em **New** (novo repositório). Nome sugerido: `holy-notes`. Deixe **Public** e crie.
2. Na página do repositório, clique em **uploading an existing file**.
3. Arraste para lá **o conteúdo da pasta** (index.html, manifest.webmanifest, sw.js e a pasta icons), não a pasta zipada. O index.html precisa ficar na raiz.
4. Clique em **Commit changes**.
5. Vá em **Settings > Pages**. Em "Branch", escolha **main** e **/ (root)**, e clique em **Save**.
6. Espere 1 a 2 minutos. O endereço será: `https://SEU-USUARIO.github.io/holy-notes/`

## Instalar no celular
- **Android (Chrome):** menu de três pontos > **Instalar app**.
- **iPhone (Safari):** botão Compartilhar > **Adicionar à Tela de Início**.

## Play Store
Abra pwabuilder.com, cole o endereço acima, gere o pacote Android e envie no Google Play Console.

## Bíblia (menu dentro do app)
O app lê o arquivo `biblia.json`, que deve ficar na mesma pasta do `index.html`.
Formato: lista de 66 livros, na ordem da Bíblia (Gênesis a Apocalipse), cada um com
`chapters` (lista de capítulos, cada capítulo é uma lista de versículos em texto).
Use somente uma versão de domínio público ou de licença livre. Sem esse arquivo, o menu Bíblia mostra um aviso.
