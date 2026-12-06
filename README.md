# 🎄 Árvore de Natal 3D

Uma árvore de Natal interativa em 3D, feita com **Next.js** e **React Three Fiber** (Three.js).

- Pinheiro gerado proceduralmente com ramos curvados e agulhas desenhadas em textura
- Bolas metálicas com reflexo, estrela dourada lapidada com halo de brilho no topo e pisca-pisca de luz quente cintilando
- Chão de neve com relevo, textura granulada e cristais cintilando; neve caindo, céu estrelado, saia da árvore e presentes com laço
- Céu noturno em degradê com lua, bloom nas luzes, presentes com papel estampado e bolas com acabamentos variados
- Laços de fita presos na árvore e vários fios de luz: dois espirais quentes, um espiral colorido no sentido contrário e cascatas verticais
- Enfeites temáticos: Papais Noéis em miniatura, bengalas, pirulitos, balas e bonecos de gengibre
- Cervos iluminados de arame com luzes na neve
- Câmera interativa: arraste para girar e role para aproximar

## Tecnologias

- [Next.js](https://nextjs.org/) (App Router)
- [React Three Fiber](https://r3f.docs.pmnd.rs/) e [Drei](https://drei.docs.pmnd.rs/)
- [Three.js](https://threejs.org/) e [postprocessing](https://github.com/pmndrs/postprocessing)

## Rodando localmente

```bash
npm install
npm run dev
```

Acesse [http://localhost:3000](http://localhost:3000).

## Desempenho em celulares, TVs e projetores

A cena escolhe sozinha um de três níveis de qualidade:

| Nível | Quando é usado | O que muda |
| --- | --- | --- |
| `alta` | Computadores | Versão completa |
| `leve` | Celulares, tablets e aparelhos fracos | Menor resolução, menos luzes, sombras simples, menos neve |
| `transmissao` | Só pela URL: ao espelhar a tela do computador num projetor/TV | Igual ao projetor, com 30 fps travados (o ritmo do espelhamento) e menos flocos de neve |
| `projetor` | Navegadores de Smart TV/projetor (Samsung Tizen, LG webOS, Android TV...) e aparelhos muito fracos | Resolução de até ~960×540, geometria simplificada, sem sombras, sem pós-processamento, uma luz de preenchimento e enfeites fundidos em poucos objetos |

Se a animação começar a travar, a cena também desce um nível automaticamente.

Para forçar um nível, use na URL `?qualidade=alta`, `?qualidade=leve` ou `?qualidade=projetor`.
Para ver a taxa de quadros na tela, acrescente `?fps` (por exemplo `?qualidade=projetor&fps`).

Ao **espelhar a tela** do computador num projetor ou TV, abra com `?qualidade=transmissao`. Melhor ainda: abra o site direto no navegador do projetor, ou use cabo HDMI.

## Deploy na Vercel

1. Acesse [vercel.com/new](https://vercel.com/new) e importe este repositório.
2. A Vercel detecta o Next.js automaticamente; não é preciso alterar nenhuma configuração.
3. Clique em **Deploy**.

## Estrutura

```
app/
  layout.js        # layout raiz e metadados
  page.js          # página com o título e a cena
  globals.css      # estilos globais
components/
  ChristmasScene.jsx  # toda a cena 3D
```
