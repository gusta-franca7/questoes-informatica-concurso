# Questões de Informática para Concursos

Banco de 200 questões de Informática para concursos policiais e de tribunais (PF, PRF, PC, PM, Polícia Penal, Guarda Municipal, TJ, Câmara dos Deputados, INSS):

- **145 questões de provas reais** (FGV, Vunesp, Cebraspe, IBFC, CPCON e outras), com gabarito oficial conferido;
- **55 questões inéditas de Inteligência Artificial**, geradas por IA no estilo Cebraspe e FGV, marcadas como "Inédita · gerada por IA" (sem gabarito oficial de banca).

Cada questão traz ficha técnica (atalhos, fórmulas, definições), observação de diferença de versão quando existe e comentário de todas as alternativas.

## Recursos

- Filtros por tópico, banca, órgão, ano, tipo (múltipla escolha ou Certo/Errado), origem e situação
- Tesoura para riscar alternativas, caderno de erros e botão Refazer
- Simulado com cronômetro e resultado no final
- **Exportar** (dentro do Simulado): baixa um caderno `.html` (imprimir ou salvar em PDF, com folha de respostas e gabarito comentado opcional) ou um `.json`, só com as questões dos filtros escolhidos
- Desempenho por tópico
- Anotações por questão (apenas no computador)
- **Caderno** por matéria ao lado das questões (no celular, abre pelo botão com ícone de caderno): 100 páginas pautadas, salvas no navegador, com botão "Baixar PDF para imprimir"

Progresso e anotações ficam salvos no `localStorage` do navegador.

## Estrutura

| Arquivo | Conteúdo |
|---|---|
| `index.html` | O site inteiro (HTML, CSS e JavaScript, sem build) |
| `questoes.json` | As 200 questões usadas pelo site |
| `lotes/` | Os lotes originais (1 a 4, 6 e 7 de provas reais, 5 de IA) |

## Formato de cada questão

```json
{
  "id": "PCMG24-17",
  "banca": "FGV", "orgao": "PC-MG", "cargo": "Investigador de Polícia I", "ano": 2024,
  "disc": "Informática", "art": "Redes de Computadores e Internet",
  "lei": "ficha técnica", "alt": "diferença de versão ou vazio",
  "enun": "enunciado", "alts": ["A", "B", "C", "D", "E"], "gab": 3,
  "com": "comentário", "fonte": "prova e gabarito usados", "tipo": "real | gerada",
  "css": "classes do card"
}
```

Certo/Errado: `alts` = `["Certo","Errado"]`, `gab` 0 = Certo, 1 = Errado.

## Como publicar no GitHub Pages

1. Envie estes arquivos para um repositório.
2. Em **Settings › Pages**, escolha *Deploy from a branch*, branch `main`, pasta `/ (root)`.
3. O site fica em `https://<seu-usuario>.github.io/<nome-do-repositorio>/`.

Para testar localmente, rode um servidor na pasta (o site carrega `questoes.json` via `fetch`):

```bash
python -m http.server 8000
```

e abra `http://localhost:8000`.
