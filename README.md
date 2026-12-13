# Pigz: Landing page "Quero vender no Pigz"

Landing page **mobile** para lojistas que querem vender no Pigz, feita a partir do layout em Adobe XD. No desktop, a página aparece dentro de uma moldura de celular (9:16) com rolagem interna.

**Stack:** React 19 · Vite 8 · CSS puro (um arquivo por componente + tokens globais) · Poppins (Google Fonts) · oxlint

## Funcionalidades

- **Header** fixo com logo e botão "Já sou parceiro"
- **Hero** com formulário de cadastro em 3 passos: contato → endereço da loja → dados da loja
  - Os passos trocam sozinhos a cada 5 s até a pessoa interagir
  - O envio final exibe um `alert` (sem backend)
- **"Você tem um novo Pigzdido!"**: cards de benefícios
- **Funcionalidades**: carrossel com troca automática a cada 5 s, barra de progresso por aba, troca manual ao tocar e transição em fade
- **Suporte e planos** (Pigz e Pagamento On-line), com contato via WhatsApp
- **Footer** com links, selos da App Store e do Google Play, redes sociais e informações legais

## Pré-requisitos

- Node.js ≥ 20.19

## Como rodar

```sh
git clone https://github.com/ruanflau/desafio_front_pigz.git
cd desafio_front_pigz
npm install
npm run dev
```

| Comando | O que faz |
|---|---|
| `npm run dev` | Servidor de desenvolvimento em `http://localhost:5173` |
| `npm run build` | Gera a versão de produção em `dist/` |
| `npm run preview` | Serve o build de produção localmente |
| `npm run lint` | Verifica o código com o oxlint |

Para ver como no celular: DevTools (F12) → modo de dispositivo.

## Estrutura

```
src/
├── assets/       Imagens e SVGs exportados do XD
├── components/   Um componente por seção (.jsx + .css)
│   ├── Header
│   ├── Hero      Formulário em 3 passos
│   ├── Field     Campos reutilizáveis: Field, SelectField, PhoneField
│   ├── Pigzdido
│   ├── Features  Carrossel com autoplay
│   ├── Support
│   ├── Plans
│   └── Footer
├── styles/
│   └── global.css   Tokens (cores, raios, fonte), botões e moldura desktop
├── App.jsx       Monta as seções na ordem da página
└── main.jsx
```

## Decisões técnicas

- **Mobile-first:** os estilos base são os do celular, e a moldura 9:16 só entra a partir de 768px.
- **Tokens no `:root`:** cores, raios de borda e fonte ficam em variáveis CSS no `global.css`, então trocar o tema é mexer em um só lugar.
- **CSS por componente:** cada seção tem o próprio `.css`, sem biblioteca de estilos, para manter o bundle pequeno.
- **Campos reutilizáveis:** `Field`, `SelectField` e `PhoneField` usam `useId` para ligar cada `label` ao seu campo.
- **Acessibilidade:** abas com `role="tab"`, `aria-selected` e `aria-live`; quem ativa "reduzir movimento" no sistema vê o carrossel e o formulário sem autoplay.
- **Commits semânticos:** padrão `tipo(escopo): descrição` (`feat`, `style`, `fix`, `docs`), com commits pequenos por componente.

## Uso de IA no desenvolvimento

Usei o Claude como apoio para cobrir lacunas nas competências exigidas e acelerar o aprendizado.

| Área | Como ajudou |
|---|---|
| Dúvidas | Estrutura de projeto React + Vite, import de assets, `useState` e `useEffect`, organização de componentes e CSS |
| Erros | Caminhos de import, `vite.config.js` sem exportar a configuração, JSX com trechos soltos |
| Layout | Hambúrguer no hero, moldura 9:16, tamanhos de texto, paleta a partir das amostras do XD |
| Comportamentos | Autoplay de 5 s, barra de progresso e fade do carrossel |
| Git | Commits semânticos, `commit --amend`, `pull --rebase` para resolver push recusado |
| Documentação | Rascunho deste README |

O Claude explicou o código passo a passo e forneceu trechos e arquivos completos, que eu li, adaptei e apliquei. As decisões de escopo, os assets, os textos finais e os commits foram meus, e todo o código foi testado localmente antes de ser enviado.
