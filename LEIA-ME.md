# Cardápio digital + Sistema da loja — Cafeteria Grãos da Serra

São **dois aplicativos**, cada um em um único arquivo, que conversam entre si pelas mesmas comandas:

| Arquivo | Onde fica | Para quê |
|---|---|---|
| `index.html` | Site publicado (o QR Code da mesa abre ele) | **App do cliente:** cardápio, pedido pelo celular e número da comanda |
| `sistema-loja.html` | Computador do caixa | **App da empresa:** caixa, comandas do dia, cozinha, resumo do dia e QR Codes |

## App do cliente (`index.html?mesa=5`)

1. O cliente escaneia o QR Code da mesa, monta o pedido e envia. O pedido vai direto para a cozinha.
2. Ele recebe o **número da comanda** (ex.: #007), que reinicia todo dia. Se pedir de novo, tudo entra na mesma comanda.
3. Ele acompanha o status (Recebido → Preparando → Pronto) e, depois de pagar, o celular mostra “PAGA”.

## Sistema da loja (`sistema-loja.html`)

PIN de acesso: **1234** (troque em `pinEquipe`, na seção CONFIGURAÇÃO do script, nos dois arquivos).

- **Caixa:** digite o número da comanda (no teclado da tela ou do computador + Enter). Aparece o pedido completo com o total. Escolha Pix, Crédito, Débito ou Dinheiro (com cálculo de troco), taxa de 10% opcional, e confirme. Dá para imprimir pré-conta e recibo.
  - **Adicionar itens:** lança produtos na comanda pelo caixa (também vão para a cozinha).
  - **Nova comanda no balcão:** para quem pede direto no balcão, sem celular.
  - **Cancelar pedido:** retira o pedido do total (pede confirmação).
- **Comandas do dia:** lista de todas as comandas abertas e pagas, com busca por número, mesa ou nome.
- **Cozinha:** painel Novos → Em preparo → Prontos, com alerta sonoro. Para um tablet na cozinha, abra `sistema-loja.html#cozinha`.
- **Resumo do dia:** total recebido, comandas pagas, ticket médio, valores por forma de pagamento, mais vendidos e impressão do fechamento.
- **QR Codes das mesas:** cole o endereço do cardápio publicado e imprima as plaquinhas.

## Modo demonstração x modo real

Com `firebase: null` na CONFIGURAÇÃO, os dois apps rodam em **modo demo**: os dados ficam no próprio navegador. Para testar, abra `index.html?mesa=1` e `sistema-loja.html` no **mesmo navegador do mesmo computador**.

Para funcionar de verdade (celular do cliente → computador do caixa), conecte o Firebase (plano gratuito):

1. Acesse https://console.firebase.google.com e crie um projeto (ex.: `graos-da-serra`).
2. **Firestore Database** → *Criar banco de dados* → modo produção → região `southamerica-east1` (São Paulo).
3. Aba **Regras**: cole o conteúdo de `firestore.rules` e publique.
4. Engrenagem → **Configurações do projeto** → *Seus apps* → ícone `</>` (Web) → registre o app e copie o objeto `firebaseConfig`.
5. Cole esse objeto no campo `firebase` da CONFIGURAÇÃO **nos dois arquivos** (`index.html` e `sistema-loja.html`). Eles precisam estar iguais.
6. Publique o `index.html` (Vercel, Netlify ou GitHub Pages).
7. No computador do caixa, abra o `sistema-loja.html` (pode ser direto do computador, com dois cliques, ou também publicado). O selo no canto passa de “MODO DEMO” para “ONLINE”.
8. Em **QR Codes das mesas**, cole o endereço publicado do cardápio e imprima.

## Editar o cardápio

Os produtos, preços e opções estão na seção CARDÁPIO do script (preços em centavos: `1590` = R$ 15,90). Ao mudar um preço, altere **nos dois arquivos**.

## Observação de segurança

O PIN protege o sistema da loja contra curiosos, mas não é um login de verdade. Para uma loja com mais movimento, o próximo passo é ativar o Firebase Authentication para a equipe.
