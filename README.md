# Duração de cupons de desconto no Brasil

Conjunto de dados do CupomDescontos.com (https://cupomdescontos.com/dados/duracao-cupons) com a duração de cupons já encerrados, por loja, entre 14/10/2026 e 22/12/2026.

- **Amostra:** 856 cupons novos e 710 encerrados, de lojas parceiras monitoradas e de Mercado Livre, Amazon e Shopee. Não representa "o mercado".
- **Resultado geral:** mediana de 3,0 dias; cerca de 30% dos cupons encerrados duraram menos de 24 horas.
- **Arquivos:** `duracao-cupons.json` (completo) e `duracao-cupons-por-loja.csv`.
- **Licença:** CC BY 4.0. Cite "CupomDescontos.com (2026). Duração de cupons no Brasil, versão 1.0".

## Limitações
- Só entram cupons encerrados; quem ainda está ativo não aparece, então a duração tende a ser menor que a real.
- O primeiro avistamento é a hora em que a sincronização (a cada 3 horas) viu o cupom, não a hora em que a loja o criou.
- O histórico começa em 14/10/2026; cupons já existentes nessa data ficaram fora.
- "Encerrado" é quando o cupom deixou de aparecer no feed.

Página canônica e atualizações: https://cupomdescontos.com/dados/duracao-cupons
