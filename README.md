# 📊 Financify - Dashboard Financeiro (Mobile-First & Dark Mode)

Um painel de controle financeiro moderno e totalmente responsivo, desenvolvido com foco em **CSS Grid Layout** e **UX Mobile**. O projeto simula uma interface de aplicativo bancário, adaptando sua navegação de uma barra lateral (desktop) para uma barra inferior (mobile).

## 🎯 Desafios Técnicos Superados
O maior objetivo deste projeto foi a implementação de um layout **adaptativo** sem o uso de frameworks (como Bootstrap), utilizando apenas CSS puro para:
1.  **Reorganização de Grid Areas:** Alternar dinamicamente entre layouts de 2 colunas e layouts verticais.
2.  **Bottom Navigation Bar:** Transformar a `sidebar` em uma barra de navegação inferior em dispositivos móveis para melhorar a acessibilidade (alcance do polegar).
3.  **Data Table Responsiva:** Garantir que tabelas de dados complexas sejam legíveis em telas pequenas através de `overflow-x` controlado.

## 🛠️ Tecnologias Utilizadas
- **HTML5:** Estrutura semântica (`main`, `aside`, `nav`, `section`).
- **CSS3 Avançado:**
  - **Grid Layout:** Uso de `grid-template-areas` para controle total do esqueleto.
  - **Flexbox:** Alinhamento de cards e itens de navegação.
  - **Media Queries:** Estratégia de adaptação para telas menores que 768px.
  - **Variables:** Gerenciamento centralizado de cores (Neon Green & Dark Background).
- **Google Fonts:** Fonte *Inter* para uma interface limpa e profissional.

## 📱 Funcionalidades
- **Overview de Saldos:** Cards interativos com indicadores de tendência (Up/Down).
- **Navegação Inteligente:** Barra lateral no desktop e menu estilo "App" no mobile.
- **Tabela de Transações:** Listagem organizada com scroll horizontal suave no celular.
- **Estética Dark Mode:** Alto contraste com detalhes em verde neon, otimizando a leitura e economizando energia em telas OLED.
