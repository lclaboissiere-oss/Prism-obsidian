# Prism-obsidian

Tema **Ideaverso** para [Obsidian](https://obsidian.md) + pacote de callouts em inglês e português.

O Ideaverso é uma adaptação do tema [Prism](https://github.com/damiankorcz/Obsidian-Prism), de Damian Korcz, com uma camada visual "pergaminho" (fundo creme, fontes serifadas), faixas coloridas nas pastas e cores personalizadas do graph view.

## Conteúdo

```
theme/Ideaverso/     ← tema (theme.css + manifest.json)
snippets/
  nick-milo-callouts.css      ← pacote de callouts do Nick Milo (nomes em inglês)
  nick-milo-callouts-pt.css   ← os mesmos callouts com nomes em PORTUGUÊS
  custom-callouts.css         ← callouts próprios: atenção, importante, prioridade, nota (💡)
```

## Instalação

### Tema
1. Copie a pasta `theme/Ideaverso` para `SEU-VAULT/.obsidian/themes/`.
2. No Obsidian: **Configurações → Aparência → Tema → Ideaverso**.

### Callouts (snippets)
1. Copie os arquivos de `snippets/` para `SEU-VAULT/.obsidian/snippets/`.
2. No Obsidian: **Configurações → Aparência → Fragmentos CSS** e ative os que quiser.

## Uso dos callouts

```markdown
> [!foguete] Meu título
> Conteúdo do callout.

> [!nota] Nota rápida
> Callout personalizado com emoji 💡 como ícone.
```

Nomes em português disponíveis: atividade, ancora, premio, bicicleta, blocos, livro, caixa, caixas, teleferico, calendario, castelo, combinar, comando, bussola, conectar, contato, cruz, digital, globo, hexagono, industria, controle, folha, localizar, mapa, marco, rede, notas, orbita, estacionamento, planeta, quebra-cabeca, arco-iris, reciclar, foguete, veleiro, roteiro, concha, navio, timao, floco-de-neve, brilhos, broto, sol, torre, trem, treino, bonde, arvores, usuario, veneziana, relogio — além dos originais em inglês.

## Créditos e licenças

- Tema base: [Prism](https://github.com/damiankorcz/Obsidian-Prism) © Damian Korcz — Licença MIT. Adaptação (Ideaverso): Luiz Laboissière.
- Callouts: [Nick Milo's Callout Pack](https://www.linkingyourthinking.com) © Nick Milo — Licença MIT. Tradução dos nomes para PT-BR: Luiz Laboissière.
- Este repositório é distribuído sob a Licença MIT (ver `LICENSE`).
