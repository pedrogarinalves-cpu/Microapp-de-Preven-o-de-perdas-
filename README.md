 LossGuard — Dashboard de Prevenção de Perdas

Micro app de página única (single-file) para monitoramento de perdas em supermercado: vencimentos, avarias, furtos e erros operacionais. Desenvolvido em parceria com a **AGAS** (Associação Gaúcha de Supermercados).

## Visão geral

O app é um dashboard estratégico que reúne, em uma só tela:

- Indicadores (KPIs) do mês: perdas totais, produtos vencidos, avarias, furtos e taxa de perdas.
- Perdas por setor (Hortifruti, Açougue, Frios e laticínios, Mercearia, Padaria).
- Perdas por motivo, em gráfico de rosca.
- Evolução mensal das perdas nos últimos 6 meses.
- Ranking dos produtos com maior perda.
- Tabela de detalhamento com nível de prioridade por item.
- Formulário para registrar uma nova ocorrência de perda.

## Tecnologia

- **HTML, CSS e JavaScript puros** — um único arquivo (`index.html`), sem build, sem dependências de pacotes e sem back-end.
- Fontes carregadas via Google Fonts (Space Grotesk, Inter, JetBrains Mono).
- Logo da AGAS carregado diretamente do site oficial (`agas.com.br`).

## Como usar

Não é necessário instalar nada.

1. Baixe o arquivo `index.html`.
2. Dê duplo-clique nele — ele abre em qualquer navegador (Chrome, Edge, Firefox, Safari).

> O logo da AGAS é carregado pela internet. Sem conexão, o restante do dashboard funciona normalmente, apenas o logo não aparece.

## Funcionalidades interativas

| Ação | Resultado |
|---|---|
| Clicar em **"Registrar perda"** no topo | Rola a página até o formulário de registro |
| Preencher e enviar o formulário | Valida se "Produto" e "Valor" foram informados; exibe confirmação da ocorrência |
| Redimensionar a janela / abrir no celular | Layout se adapta (colunas viram lista única) |

## Dados exibidos

Todos os números do dashboard (KPIs, gráficos e tabela) são **dados de exemplo fixos no código**, usados para demonstrar o layout. Não há conexão com banco de dados ou planilha — para uso real, é necessário integrar o app a uma fonte de dados.

## Estrutura do arquivo

```
index.html
├── <style>   → toda a estilização (paleta de cores, tipografia, responsividade)
├── <body>    → cabeçalho, KPIs, gráficos, tabela e formulário
└── <script>  → data atual, rolagem até o formulário e validação de envio
```

## Próximos passos sugeridos

- Conectar o formulário a uma planilha ou banco de dados para persistir os registros.
- Substituir os dados de exemplo por dados reais do supermercado.
- Adicionar autenticação, caso o app seja usado por múltiplas lojas ou setores.
