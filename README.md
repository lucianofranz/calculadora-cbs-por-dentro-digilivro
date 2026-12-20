# Calculadora CBS e IBS por dentro – Plano de internet (2027)

Site estático (HTML, CSS e JavaScript num único `index.html`), sem build e sem dependências.
Calcula o novo preço do plano que repassa a CBS e o IBS por dentro e mantém o valor que o provedor recebe hoje.
As contas são as mesmas da planilha `Calculadora_CBS_por_dentro_plano_internet.xlsx`.

## Publicar na Vercel

1. Crie um repositório no GitHub e envie estes arquivos para a raiz:
   - `index.html`
   - `vercel.json`
   - `README.md`
2. Na Vercel: **Add New → Project → Import** o repositório.
3. Em **Framework Preset**, escolha **Other**. Deixe Build Command e Output Directory em branco.
4. Clique em **Deploy**.

Cada novo `git push` na branch principal publica uma nova versão automaticamente.

## Testar no computador

Abra o `index.html` direto no navegador. Não precisa de servidor.

## Onde mudar os valores padrão

No final do `index.html`, dentro de `<script>`:
- `PRECOS`: preços atuais iniciais da tabela de planos.
- `LIVRE`: valor inicial do plano livre.

Os valores padrão das entradas (preço atual, % imune, alíquotas e % de crédito sobre a alíquota) estão nos atributos `value` dos campos, na seção **Entradas**.
