# Projeto Aula

Repositório de exercícios de aula com três landing pages estáticas, feitas para praticar estrutura HTML e estilização com CSS.

## O que foi praticado

- Estrutura de landing pages com cabeçalho, seção principal, título, texto e botão
- Estilização com CSS e fontes do Google Fonts
- Organização de mais de um projeto no mesmo repositório, cada um em sua própria pasta

## Páginas incluídas

- **We Care** (`index.html`, na raiz) — landing page de um pet shop fictício, com menu, imagem e texto de apresentação
- **Easy Shopping** (`Easy Shopping/index.html`) — landing page em inglês sobre compras pelo celular, com layout em duas colunas
- **Wide Coverage** (`Wide Coverage/index.html`) — landing page sobre corridas compartilhadas, com menu, imagem e texto de apresentação

## Tecnologias

- HTML
- CSS
- Google Fonts (Montserrat e Oswald)

## Observações

- Os textos das páginas são textos de preenchimento (lorem ipsum) ou textos genéricos em inglês — são exercícios de layout, não sites de negócios reais.
- Não há JavaScript neste repositório.

## Como rodar localmente

Cada página é independente. Basta abrir o arquivo `index.html` da página desejada no navegador:

- `index.html` — We Care
- `Easy Shopping/index.html` — Easy Shopping
- `Wide Coverage/index.html` — Wide Coverage

Também é possível servir a pasta com um servidor simples:

```bash
python3 -m http.server 8000
```

E acessar `http://localhost:8000` (ou `http://localhost:8000/Easy%20Shopping/` e `http://localhost:8000/Wide%20coverage/` para as outras páginas).
