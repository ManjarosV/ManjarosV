# Créditos e notas de produção

## Conceito e direção
- Identidade visual "Pokédex de terminal / handheld retrô" desenhada para este perfil.
- Paleta fixa (8 cores): `#0F0F1B` `#1E1B4B` `#4C1D95` `#7C3AED` `#A78BFA` `#EDE9FE` `#22C55E` `#F472B6`.

## Sprites e arte
- **Sprites de seção** (`sprite-sobre.svg`, `sprite-stack.svg`, `sprite-projetos.svg`, `sprite-agora.svg`, `sprite-contato.svg`): pixel art **original**, desenhada por mim nesta paleta, em grade baixa (24x24 / 32x32) com escala por múltiplo inteiro e `shape-rendering="crispEdges"`.
  - Inspiração temática (não cópia de asset): Porygon/Rotom (STACK, digital), Cleffa/Minior (PROJETOS, espacial), Magnemite (AGORA, flutuante). As formas foram reinterpretadas e redesenhadas do zero na paleta do projeto.
- **Referências consultadas para silhueta/tema**: [PokéSprite](https://github.com/msikma/pokesprite) (MSIKMA) e [PokeAPI Sprites](https://github.com/PokeAPI/sprites) — usados apenas como referência de tema/silhueta; **nenhum sprite original foi colado** nem mantido com paleta GBA.
- **Hero, cabeçalhos de seção, divider, caixa de diálogo, ícones, rodapé e placeholder**: desenhados por mim (SVG pixel-art/UI).

## Técnica
- Animações feitas em **SVG com CSS embutido** (`@keyframes`), sem JavaScript (compatível com a restrição do GitHub Markdown).
- Ciclos discretos (2–4 frames/estados), movimento de 1–2 px, loop infinito contínuo.
- Transparência real (fundo transparente nos sprites/ícones).
- Sem anti-aliasing, sem gradiente suave, cores chapadas.

## Tipografia
- Títulos/HUD: referência estética a fontes pixel (Press Start 2P / Silkscreen).
- Texto corrido: fonte monoespaçada/legível (JetBrains Mono / system monospace) para conforto de leitura.

## Como usar
1. Copie o conteúdo desta pasta para o repositório `ManjarosV/ManjarosV` (profile README).
2. Substitua `assets/preview-placeholder.svg` pelos GIFs reais dos projetos (`assets/preview-nebulaai.gif`, `assets/preview-ps5.gif`) e atualize os comentários no `README.md`.
3. Confirme os links de contato no `README.md`.

## Licença das referências
- PokéSprite: ver licença no repositório original (sprites de Pokémon são propriedade da Nintendo/Game Freak/The Pokémon Company; uso de referência aqui é fan-made/não comercial).
- PokeAPI sprites: ver licença/termos no repositório PokeAPI.