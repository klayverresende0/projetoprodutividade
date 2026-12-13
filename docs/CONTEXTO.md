# Contexto do projeto

- **Produto:** Ritmo — painel pessoal de produtividade diária, personalizado para Klayver.
- **Stack e execução:** aplicação estática em HTML, CSS e JavaScript nativo, servida e compilada pelo Vite 6 (`npm run dev`, `npm run build`, `npm run preview`). O projeto é ESM; não usa React, TypeScript ou Tailwind.
- **Ponto de entrada:** `index.html` contém a página inteira: estrutura visual, estilos em `<style>` e lógica em `<script>`.
- **Pastas:** `docs/` contém documentação do projeto. `.agents/skills/` contém playbooks de agentes, não código do produto. Não há diretórios de páginas, componentes ou rotas no repositório atual.
- **Rotas/páginas:** uma única página, a raiz (`/`), definida em `index.html`; não há roteador nem páginas adicionais.
- **Seções principais:** cabeçalho e data; apresentação; resumo de foco e produtividade; lista e formulário de metas; histórico recente; nível e lembrete gentil. Todas são seções da página única.
- **Componentes reutilizáveis:** não há biblioteca ou componentes separados. Elementos de interface, como cartões, botões, metas e histórico, estão implementados diretamente em `index.html`.
- **Tema e estilos:** CSS global e responsivo no bloco `<style>` de `index.html`; paleta verde, fundos claros e tipografia Inter com fontes de sistema. Breakpoints em 760px e 440px; respeita preferência por movimento reduzido. Não há configuração Tailwind.
- **Dados e persistência:** sem backend, Supabase ou banco de dados identificado. Metas e histórico são armazenados no `localStorage` do navegador pela chave `ritmo-klayver-goals-v1`; o estado diário é separado por data. Não foi encontrado `docs/DB_SCHEMA.json`.
- **Convenções para edições futuras:** preserve a implementação simples em HTML/CSS/JavaScript nativo e concentre alterações da interface em `index.html`; mantenha o layout responsivo e os estilos acessíveis de foco; escape texto de usuário antes de inseri-lo no HTML; considere compatibilidade com os dados existentes no `localStorage`. Não introduza framework, dependência, rota ou integração de banco sem necessidade explícita.
