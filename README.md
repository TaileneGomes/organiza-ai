# Organiza Aí! 🧺

Protótipo jogável de um jogo mobile de organização contra o relógio, criado por **Tailene Gomes da Silva (Tay)** como projeto paralelo ao PlantãoCerto.

## Como jogar

Arraste cada item bagunçado para a prateleira certa — ou toque no item e depois na prateleira — antes que o tempo acabe.

- Acertos seguidos aumentam o **combo** e os pontos
- Errar a prateleira tira **3 segundos** e zera o combo
- **Dica** destaca um item e a prateleira certa (−30 pontos)
- **+10s** pode ser usado uma vez por fase
- O relógio só começa no primeiro toque

## Fases do protótipo

| Fase | Itens | Tempo |
| --- | ---: | ---: |
| 💊 Farmácia | 9 | 60s |
| 🥕 Feira | 12 | 75s |
| 💅 Salão | 12 | 70s |
| 🧳 Mala de viagem (bônus) | 16 | 90s |

## Como rodar

O protótipo inteiro está em um único arquivo: `index.html` (HTML, CSS e JavaScript, sem build e sem dependências para instalar).

**Opção 1 — direto no navegador:** baixe/clone o repositório e abra o `index.html`.

**Opção 2 — servidor local:**

```bash
python3 -m http.server 8000
# depois abra http://localhost:8000 no navegador
```

> As fontes vêm do Google Fonts; sem internet, o jogo usa as fontes padrão do aparelho e continua jogável.

## Estrutura

```text
organiza-ai/
├── index.html   # jogo completo (telas, fases, lógica, sons)
└── README.md
```

## Próximas fases do projeto

1. **Validação** — testar com 10 pessoas e observar: jogam de novo sem pedir? Compartilham o placar? Voltam no dia seguinte?
2. **Mais conteúdo** — novos temas (geladeira, quarto, escritório, pet shop) e dificuldade progressiva
3. **Retenção** — desafio do dia, recompensa diária, ranking e temas desbloqueáveis
4. **Versão mobile** — empacotar para Android (PWA/Capacitor ou port para Godot) e testar fechado na Play Store
5. **Monetização** — anúncio recompensado por tempo/dica extra, remover anúncios e temas especiais

## Status

Protótipo de validação (dez/2026). Sem cadastro, sem compras e sem anúncios reais nesta versão.
