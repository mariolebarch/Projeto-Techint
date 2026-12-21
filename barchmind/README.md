# BarchMind — Engenharia e Construção

**Inteligência operacional para obras e manutenção industrial.** Três painéis
analíticos que cruzam planilhas operacionais do dia a dia de um contrato de
engenharia e construção — mão de obra, improdutividades e saldo de HH das
Ordens de Serviço — e mostram onde a obra está desviando do planejado.

> 🧪 **Projeto demonstrativo.** Todos os dados (pessoas, matrículas, OS,
> contratos, valores, cliente "Delta Siderurgia") são **100% fictícios**,
> gerados para fins de portfólio.

🔗 **Demo ao vivo:** https://mariolebarch.github.io/Dash_BarchMind/

![Página inicial](docs-img/home.png)

## Painéis

| Painel | O que cruza | Destaques |
|---|---|---|
| **Efetivo × Empilhamento** (`efetivo.html`) | Apontamento diário de presença × planejamento semanal de mão de obra por OS e função | Confronto planejado × real, curva S, absenteísmo, presentes por contrato (ALFA/BETA), exportação `.xlsx`, relatório por e-mail com imagens |
| **Improdutividades** (`improdutividades.html`) | Interferências registradas × situação dos RDCs × responsabilidade (BarchMind × Cliente) × supervisor | Controle de SLA (previsto × real), curva S, ranking de interferências, insights gerenciais automáticos |
| **Saúde das OS's** (`saude-os.html`) | Relatório de saldo de HH por OS, função e contrato (ALFA/BETA/GAMA) | Velocímetro de consumo, saúde por contrato, projeção de dias de saldo por cargo, suplementação, exportação `.xlsx`/PDF |

## Telas

| Efetivo × Empilhamento | Improdutividades | Saúde das OS's |
|---|---|---|
| ![Efetivo](docs-img/efetivo.png) | ![Improdutividades](docs-img/improdutividades.png) | ![Saúde das OS](docs-img/saude-os.png) |

## Como funciona

- **Sem backend, sem build.** Cada painel é um único arquivo HTML (HTML + CSS + JS).
- **ETL 100% no navegador:** ao importar uma planilha pela engrenagem
  (⚙ → *Atualizar dados*), o painel lê o `.xlsx`/`.xlsb` com
  [SheetJS](https://sheetjs.com/), transforma e calcula tudo localmente —
  nenhum dado sai do computador de quem importou.
- **Dados embutidos:** as páginas publicadas já vêm com um *bundle* JSON
  fictício embutido, então abrem prontas.
- Tema claro/escuro, responsivo, exportação de tabelas para Excel e de
  telas para PNG/PDF.

## Estrutura

```
index.html                 Página inicial (hub dos painéis)
efetivo.html               Painéis prontos, com dados fictícios embutidos
improdutividades.html      (gerados a partir de src/ + bundle)
saude-os.html
src/                       Templates dos painéis (placeholder __DATA_JSON__ + ETL em JS)
dados-exemplo/             Planilhas fictícias no formato esperado por cada painel
scripts/build.py           Injeta um bundle.json num template -> HTML autocontido
assets/logo-barchmind.svg  Logo
docs-img/                  Capturas de tela
```

## Testar com as planilhas de exemplo

1. Abra qualquer template de `src/` (ou um painel pronto) no navegador.
2. Clique na engrenagem → **Atualizar dados** e selecione a planilha
   correspondente em `dados-exemplo/`.

## Gerar uma página pronta a partir de um bundle

```bash
python scripts/build.py bundle.json -t src/saude-os.html -o saude-os.html
```

O bundle é o JSON produzido pelo próprio ETL do painel após a importação
(disponível no console do navegador, por exemplo
`BarchMindSaude.bundleJson()`, `BarchMindImprod.getBundleCompact()` ou
`BarchMind.efetivo.bundleJSON()`).

---

BarchMind · Engenharia e Construção — projeto demonstrativo com dados fictícios.
