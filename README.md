# Synvest - Dashboard Financeiro

Interface web responsiva para visualização e acompanhamento de investimentos em renda fixa, contendo resumo de saldos, gráficos de patrimônio, carteira de ativos, oportunidades de aplicação e simulador de rendimentos.

## Tecnologias Utilizadas

* HTML5
* Tailwind CSS
* JavaScript (alternância entre tema claro e escuro)
* Font Awesome

## Funcionalidades

* **Resumo de Saldos:** Exibição de Saldo Total, Investimentos e Valor Disponível, com layout adaptado para dispositivos móveis e desktop.
* **Gráficos em SVG:** Gráfico de área para evolução do patrimônio e gráfico de rosca interativo (via CSS) para distribuição por categoria de ativos.
* **Minha Carteira:** Tabela com rolagem interna listando ativos, valores investidos, rentabilidade e vencimentos.
* **Simulador e Histórico:** Interface para simulação de aportes/prazos e listagem recente de transações.
* **Tema Claro e Escuro:** Alternância de cores em toda a interface por meio da classe `dark` no elemento raiz.

## Uso de Inteligência Artificial no Desenvolvimento

Durante o desenvolvimento deste projeto, contei com o auxílio de inteligência artificial nas seguintes etapas:

* Implementação do funcionamento responsivo da barra lateral (menu) no celular utilizando apenas HTML e CSS.
* Criação dos gráficos em SVG e das linhas decorativas estilizadas nos cards de saldo.
* Estilização do botão deslizante (`input range`) no simulador de rendimentos.
* Aplicação das animações e transições no card da barra lateral.
* Configuração da estrutura de classes para o funcionamento do modo escuro.

## Como Executar

1. Clone ou baixe este repositório.
2. Certifique-se de que os arquivos CSS compilados do Tailwind (`css/style.css`) e o script de tema (`js/theme.js`) estejam nos respectivos diretórios.
3. Abra o arquivo `index.html` diretamente no navegador ou utilize a extensão **Live Server** no VS Code.
4. Ou se preferir, pelo link: [Visualizar Dashboard Synvest](https://samuelidn.github.io/Synvest/)