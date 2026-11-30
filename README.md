<div align="center">
  <img src="./assets/repo-banner.svg" width="100%" alt="Eleições 2026 — Urnas e Pesquisas" />
</div>

<br/>

Repositório com os scripts de dados, bases consolidadas e o mapa interativo usados na cobertura das eleições de 2026 na Central de Dados O POVO+.

Aplicação publicada: **[mapa-ceara-presidente.web.app](https://mapa-ceara-presidente.web.app)**

## O que faz parte do projeto

1. **Mapa dos 6.647 locais de votação do Ceará (`frontend/` e `pipeline/espacial_ceara/`):**
   Mapeia cada escola e local de votação nos 184 municípios cearenses comparando o 1º e o 2º turno. Como são mais de 6.600 pontos na tela ao mesmo tempo, a renderização foi feita em **HTML5 Canvas** sobre o Leaflet para não travar o navegador no celular, com busca em memória por nome de colégio ou bairro.
2. **Os 71 colégios que mudaram de lado (`data/`):**
   O cruzamento das seções mostrou que exatamente 71 locais de votação do Ceará tiveram virada de vencedor entre o 1º e o 2º turno.
3. **Agregador de pesquisas vs. resultado das urnas (`pipeline/agregador/`):**
   Scripts usados antes da eleição para calcular médias móveis das pesquisas e, depois da abertura das urnas, medir o erro médio dos institutos por estado.

## Estrutura de pastas

```text
├── frontend/                  # Página do mapa interativo (HTML, CSS, JS + GeoJSON dos turnos e bairros)
├── pipeline/
│   ├── agregador/             # Cálculo do agregador e comparação entre pesquisas e urnas
│   ├── apuracao_tse/          # Scripts de coleta da API do TSE no 2º turno
│   └── espacial_ceara/        # Cruzamento das seções eleitorais e geração de relatório em PDF
├── data/                      # CSVs finais (6.647 locais, 71 viradas e acurácia por estado)
└── reports/                   # Relatório compilado com os destaques por município e bairro
```

## Como testar no computador

Para abrir o mapa localmente, basta servir a pasta `frontend/`:

```bash
python -m http.server 8080 -d frontend
```

Depois acesse `http://localhost:8080`.

Para rodar os scripts de análise em `pipeline/`:

```bash
pip install pandas numpy requests plotly reportlab
python pipeline/espacial_ceara/compilar_pdf_direto.py
```

---

**Ayuri Reis** — [Portfólio](https://ayurisreis.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/ayuri-reis-026317345/)
