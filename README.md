# Interface de Solicitação de Orçamento: Construção e Reforma

Este projeto apresenta uma interface web funcional e responsiva para a captura de leads e solicitações de orçamento no setor de construção civil. A aplicação foca na usabilidade (UX) e na validação de dados em tempo real, utilizando uma arquitetura baseada em eventos para manipulação de componentes de interface, como modais e recibos dinâmicos.



## Características Técnicas

A aplicação foi construída utilizando uma abordagem vanilla (sem frameworks externos), garantindo performance otimizada e facilidade de integração em sistemas maiores:

1. **Estrutura Semântica (HTML5):** Utilização de formulários estruturados com inputs específicos para tipos de dados (number, text, select) e áreas de texto para descrições detalhadas.
2. **Design System Customizado (CSS3):** * Esquema de cores baseado em tons de verde petróleo (#00796b) para transmitir profissionalismo e confiança.
    * Uso de sombras suaves e bordas arredondadas (border-radius: 20px) seguindo tendências modernas de UI.
    * Layout responsivo que se adapta a dispositivos móveis e desktops via Viewport Meta Tag.
3. **Lógica de Interatividade (JavaScript):**
    * Interceptação de submissão de formulário via `preventDefault()`.
    * Sistema de Modal customizado para confirmação de dados.
    * Geração dinâmica de "Recibo de Solicitação" injetado no DOM após a confirmação.

## Funcionalidades Implementadas

* **Captura de Leads Profissional:** Coleta de nome, contato, tipo de projeto (Construção, Reforma, Ampliação), custo estimado e descrição de materiais.
* **Feedback Multicamadas:**
    1. **Estado de Foco:** Feedback visual quando o usuário interage com os campos.
    2. **Confirmação em Modal:** Camada de segurança que permite ao usuário revisar os dados antes do envio final.
    3. **Persistência Visual (Receipt):** Exibição dos dados enviados na própria página para referência do usuário.
* **Validação de Entrada:** Campos obrigatórios (`required`) integrados para evitar o envio de formulários incompletos.

## Fluxo de Processamento de Dados

O fluxo de dados da aplicação segue a ordem:
1. Entrada de dados pelo usuário.
2. Escuta do evento `submit` pelo JavaScript.
3. Extração de valores dos inputs via `getElementById`.
4. Atualização das propriedades `innerText` dos elementos do Modal.
5. Transição de estado de visibilidade (`display: block`) do componente de confirmação.
6. Renderização final do resumo dos dados na interface principal.



## Como Executar

Por ser uma aplicação baseada em tecnologias padrão de mercado (Client-Side), a execução é simples:

1. Baixe o arquivo HTML do projeto.
2. Execute-o em qualquer navegador (Chrome, Firefox, Safari ou Edge).

## Estrutura do Arquivo

* **CSS:** Estilos encapsulados para garantir que a interface seja autocontida.
* **Main/Section:** Organização clara do conteúdo principal e componentes secundários (modais).
* **Script:** Lógica de manipulação de eventos e atualização dinâmica de conteúdo isolada ao final do arquivo.
