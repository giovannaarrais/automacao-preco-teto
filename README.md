# 📊 Automação de Preço-Teto de Ações — Método Décio Bazin

Workflow desenvolvido no **n8n** para automatizar a análise de ações utilizando o método de Décio Bazin.

O projeto surgiu de uma necessidade pessoal de acompanhar investimentos de forma mais organizada, automatizando cálculos, consultas de indicadores e geração de relatórios.

## ⚙️ Funcionalidades

- Cálculo de preço-teto com base na média de dividendos.
- Margem de segurança personalizada por ativo.
- Integração com Google Sheets para gerenciamento das ações.
- Consulta de cotação e indicadores fundamentalistas (ROE, P/L e P/VP).
- Alertas baseados em critérios definidos.
- Geração e envio automático de relatórios por e-mail.

## 🔄 Funcionamento

1. Consulta as ações e configurações na planilha.
2. Coleta cotações, dividendos e indicadores.
3. Calcula o preço-teto de cada ativo.
4. Compara os resultados com os critérios definidos.
5. Gera e envia o relatório por e-mail.

## 🗂️ Estrutura do projeto

- `capturas/`: imagens e vídeo demonstrativo da automação.
- `modelo-google-sheets/`: planilha modelo para configuração dos ativos.
- `workflow/`: arquivo JSON para importação do fluxo no n8n.

## 🚀 Como utilizar

1. Importe `workflow/workflow.json` no n8n.
2. Configure as credenciais e integrações necessárias.
3. Utilize a planilha modelo como referência.
4. Cadastre os ativos e personalize os percentuais.
5. Execute o workflow.

## ⚠️ Atenção

Projeto de caráter educacional e experimental. Os resultados são referências para estudo e apoio à análise fundamentalista, não constituindo recomendações de compra ou venda de ativos.