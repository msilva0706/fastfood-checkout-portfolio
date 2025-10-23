# 🧠 Lógica de Programação - Lanchonete Sabor & Co.

Este documento detalha a lógica implementada no bloco `<script>` do arquivo `index.html`. O objetivo foi criar uma aplicação robusta e simples usando JavaScript puro, focada na manipulação de dados e do DOM.

## 1. Estrutura de Dados (Cardápio e Carrinho)

### Cardápio (`menu`)
O cardápio é definido como um *Array de Objetos* (`const menu = [...]`).
* Cada objeto representa um produto com propriedades: `id` (chave primária), `name`, `desc`, `price`, e `img`.

### Carrinho (`cart`)
O carrinho é um *Array de Objetos* simplificado (`let cart = [...]`).
* Cada objeto armazena apenas o `id` do produto e a `qty` (quantidade).
* **Persistência:** O carrinho é inicializado lendo o `localStorage` (`JSON.parse(localStorage.getItem('demo_cart') || '[]')`), garantindo que o pedido não seja perdido ao recarregar a página.

## 2. Renderização

### Renderização do Menu (`renderMenu(list)`)
1.  Limpa o container (`itemsEl.innerHTML = ''`).
2.  Itera sobre a lista de produtos (`list.forEach`).
3.  Cria o elemento HTML (`div` com classe `.item`) e insere o conteúdo dinâmico (nome, preço, descrição, imagem) usando *Template Strings* (`div.innerHTML = \`...\``).
4.  Anexa um `data-id` no botão "Adicionar" para identificar o produto.

### Renderização do Carrinho (`renderCart()`)
1.  Limpa o container do carrinho (`cartList.innerHTML = ''`).
2.  **Cálculo Total:** Itera sobre o `cart` e usa `menu.find(m => m.id === row.id)` para buscar o preço de cada item e acumular a soma total.
3.  Para cada item, cria a linha do carrinho (`div` com classe `.cart-row`), exibindo nome, preço unitário, quantidade e total parcial.
4.  Cria botões de ação (`+`, `-`, `Remover`) com atributos `data-action` e `data-id` para delegar os eventos.

## 3. Lógica do Carrinho (Manipulação de Eventos)

O sistema utiliza **Delegação de Eventos** no `document.addEventListener('click', e => {...})` para gerenciar as interações.

### Ações de Adicionar (`.add`)
1.  Obtém o `id` do produto via `dataset`.
2.  Verifica se o produto já existe no `cart` (`cart.find`).
3.  Se existir, incrementa a `qty`.
4.  Se não existir, adiciona um novo objeto `{id, qty: 1}` ao `cart`.
5.  Chama `saveAndRender()`.

### Ações de Ajuste/Remoção no Carrinho (`[data-action]`)
1.  Obtém `id` e `action` (inc/dec/remove) via `dataset`.
2.  Encontra o índice do item no `cart` (`cart.findIndex`).
3.  Executa a lógica:
    * `inc`: Aumenta `qty`.
    * `dec`: Diminui `qty`. Se `qty` chegar a `0`, remove o item do array (`cart.splice`).
    * `remove`: Remove o item diretamente (`cart.splice`).
4.  Chama `saveAndRender()`.

### Função de Persistência e Atualização (`saveAndRender()`)
* Responsável por salvar o estado atual do `cart` no `localStorage` e chamar `renderCart()` para atualizar a interface.

## 4. Busca em Tempo Real

* O evento `input` do campo de busca (`searchInput.addEventListener('input', ...)`) é utilizado.
* Filtra o array `menu` com base no valor digitado (`q`). A busca é insensível a maiúsculas/minúsculas (`toLowerCase()`) e verifica tanto o `name` quanto a `desc` do produto.
* Chama `renderMenu()` com o array filtrado.

## 5. Finalização do Pedido (Integração WhatsApp)

* O botão "Finalizar Pedido" (`toggleForm`) apenas exibe o formulário se o carrinho não estiver vazio.
* O botão "Enviar Pedido" (`placeOrder`) executa a lógica principal:
    1.  Valida campos obrigatórios (nome, telefone).
    2.  Constrói a mensagem (`message`) em uma string formatada, agregando os dados do cliente e os detalhes dos itens do carrinho (buscando o nome e preço de cada um no array `menu`).
    3.  Codifica a mensagem (`encodeURIComponent`) e usa a API do WhatsApp (`https://api.whatsapp.com/send?phone=...&text=...`) para abrir uma nova janela com a conversa preenchida.
    4.  Limpa o `cart`, o `localStorage` e oculta o formulário.

---
[⬅️ Voltar ao README.md](README.md)