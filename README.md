# Automação de Coleta e Tratamento de Indicadores Financeiros (n8n)

Fluxo de automação desenvolvido no **n8n** para eliminar a coleta manual de indicadores econômicos, consumindo dados diretamente da **API oficial de Dados Abertos do Banco Central do Brasil (BCB)** e entregando uma planilha estruturada pronta para análise financeira ou ingestão em BI.

---

## Etapas do Fluxo

1. **Gatilho (`Manual Trigger`):** Disparo sob demanda (facilmente adaptável para `Schedule Trigger` diário).
2. **Extração (`HTTP Request`):** Consulta `GET` à API pública do Banco Central para obtenção da série histórica da taxa Selic.
3. **Transformação (`Edit Fields / Set`):** Limpeza, tipagem numérica (`selic_numerica`) e seleção dos campos relevantes.
4. **Exportação (`Convert to File`):** Geração automatizada de arquivo Excel (`.xlsx`) pronto para consumo pelas áreas de Negócio.

![Fluxo de Automação no n8n](print_n8n.png)

---

## Como Importar no n8n

1. Baixe o arquivo `fluxo_selic_bcb.json` deste repositório.
2. No seu painel do **n8n**, crie um novo workflow, clique no menu **`...`** (canto superior) e selecione **Import from File**.
