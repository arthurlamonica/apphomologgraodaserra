# Cardápio digital — Cafeteria Grãos da Serra

Site com cara de aplicativo: o cliente escaneia o QR Code da mesa, faz o pedido pelo celular, o pedido chega na cozinha na hora e ele paga no caixa informando o **número da comanda**.

## Páginas

Tudo fica em um único arquivo, o `index.html` (estilo, código, fotos e logo embutidos). A tela muda conforme o endereço:

| Endereço | Quem usa | Para quê |
|---|---|---|
| `index.html?mesa=5` | Cliente | Cardápio, carrinho, envio do pedido e acompanhamento da comanda |
| `index.html#cozinha` | Cozinha | Painel em tempo real: Novos → Em preparo → Prontos (com alerta sonoro) |
| `index.html#caixa` | Caixa | Digita o nº da comanda, vê o pedido completo e o total, registra o pagamento e imprime recibo |
| `index.html#qrcodes` | Dono | Gera e imprime as plaquinhas com o QR Code de cada mesa |

PIN da equipe (cozinha e caixa): **1234**. Troque no `index.html`, procurando por `pinEquipe` (seção CONFIGURAÇÃO do script).

## Como funciona a comanda

1. O cliente envia o primeiro pedido e recebe um número (ex.: **#007**). O número reinicia todo dia.
2. Ele pode pedir mais vezes, e tudo entra na mesma comanda.
3. No caixa, a atendente digita o número, vê todos os pedidos com o valor total e confirma o pagamento (Pix, crédito, débito ou dinheiro com cálculo de troco; taxa de 10% opcional).
4. O celular do cliente mostra “PAGA” na hora. Se ele quiser pedir de novo, abre uma nova comanda.

## Modo demonstração x modo real

Com `firebase: null` na seção CONFIGURAÇÃO do `index.html`, o app roda em **modo demo**: tudo fica salvo no próprio navegador. Para testar, abra `index.html?mesa=1`, `index.html#cozinha` e `index.html#caixa` em abas do **mesmo navegador**.

Para funcionar **entre celulares, cozinha e caixa**, conecte o Firebase (plano gratuito):

1. Acesse https://console.firebase.google.com e crie um projeto (ex.: `graos-da-serra`).
2. Menu **Firestore Database** → *Criar banco de dados* → modo produção → região `southamerica-east1` (São Paulo).
3. Aba **Regras**: cole o conteúdo de `firestore.rules` e publique.
4. Engrenagem → **Configurações do projeto** → *Seus apps* → ícone `</>` (Web) → registre o app e copie o objeto `firebaseConfig`.
5. Cole esse objeto no `index.html`, no campo `firebase` da seção CONFIGURAÇÃO.
6. Publique o site (Vercel, Netlify ou GitHub Pages). Não precisa de build: são arquivos estáticos.
7. Abra `index.html#qrcodes` no site publicado, confira o endereço e imprima as plaquinhas.

## Editar o cardápio

Todos os produtos, preços e opções estão no `index.html`, na seção CARDÁPIO do script (preços em centavos: `1590` = R$ 15,90). As fotos ficam embutidas no objeto `IMG`.

## Observação de segurança

O PIN protege as telas da equipe contra curiosos, mas não é um login de verdade. Para uma loja com mais movimento, o próximo passo é ativar o Firebase Authentication para a equipe.
