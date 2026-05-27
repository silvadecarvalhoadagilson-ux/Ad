Crie um site completo, moderno e altamente profissional da Bíblia Aramaica Interlinear Peshitta utilizando como base o conteúdo presente no arquivo WebArchive atualizado.

OBJETIVO:
Reconstruir integralmente o site da Bíblia Aramaica Interlinear contendo todos os livros bíblicos, capítulos e versículos organizados corretamente de Gênesis até Apocalipse, utilizando os dados extraídos do arquivo atualizado.

ESTRUTURA DO SITE:
- Página inicial elegante estilo aplicativo premium.
- Navegação moderna por:
  - Livro
  - Capítulo
  - Versículo
- Separação entre:
  - Antigo Testamento
  - Novo Testamento
- Sistema de busca global de versículos.
- Página de favoritos.
- Dicionário Aramaico.
- Página “Sobre a Peshitta”.
- Página “Metodologia”.
- Página “Contato”.

FUNCIONALIDADES:
- Leitura interlinear:
  - texto aramaico/siríaco;
  - tradução em português;
  - alinhamento elegante dos versículos.
- Tema escuro/claro.
- Responsividade total mobile + desktop.
- Rolagem contínua de leitura.
- Favoritos salvos localmente.
- Navegação rápida entre capítulos.
- Pesquisa instantânea.
- Lazy loading para evitar travamentos.
- Carregamento progressivo dos livros.
- Estrutura otimizada para SEO.
- Performance otimizada.
- Interface semelhante a aplicativos modernos de leitura bíblica.

DESIGN:
- Estilo visual contemplativo e sofisticado.
- Tipografia elegante.
- Cards modernos.
- Animações suaves.
- Layout minimalista premium.
- Hero section semelhante ao aplicativo original da Peshitta.
- Fundo moderno com excelente contraste de leitura.
- Interface inspirada em:
  - Bíblia interlinear moderna;
  - aplicações premium de leitura espiritual.

ARQUITETURA:
- Utilizar:
  - Next.js
  - React
  - TailwindCSS
- Estruturar os dados por:
  /books
    /genesis
    /exodus
    /john
- Cada livro contendo:
  - capítulos;
  - versículos;
  - aramaico;
  - português.

FORMATO DOS DADOS:
Cada versículo deve seguir:

{
  "book": "John",
  "chapter": 1,
  "verse": 1,
  "aramaic": "ܒܪܫܝܬ...",
  "portuguese": "No princípio era o Verbo..."
}

REQUISITOS IMPORTANTES:
- NÃO gerar páginas vazias.
- NÃO causar erros de memória.
- NÃO carregar toda a Bíblia de uma só vez.
- Utilizar paginação inteligente.
- Separar os dados em módulos JSON leves.
- Garantir estabilidade total da aplicação.
- Evitar timeout e travamentos.

OBJETIVO FINAL:
Entregar um site completo da Bíblia Aramaica Interlinear Peshitta, moderno, rápido, elegante, funcional e pronto para deploy em:
- Vercel
- Netlify
- Cloudflare Pages
- GitHub Pages

UTILIZAR TODO O CONTEÚDO PRESENTE NO ARQUIVO WEBARCHIVE ATUALIZADO COMO BASE DOS VERSÍCULOS.
