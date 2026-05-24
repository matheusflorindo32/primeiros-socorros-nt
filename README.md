# 🩹 Primeiros Socorros NT

**APH. Stop The Bleed®. SBV. Salvar vidas é a missão.**

> Repositório oficial de conteúdo dos cursos de primeiros socorros do Núcleo Tático.
> **85 aulas | 132h de conteúdo | 5 cursos | Padrão elite baseado nas diretrizes mais atuais.**

---

## Estrutura do Repositório

```
primeiros-socorros-nt/
├── index.json                    ← Índice mestre (todos os cursos linkados)
├── CONTROLE-AULAS.json           ← Controle didático de todas as aulas
├── _schema/
│   └── aula.schema.json          ← Schema JSON padrão para todas as aulas
└── cursos/
    ├── NT-ESC-001/               ← Primeiros Socorros Básico (19 aulas / 16h)
    ├── NT-ESC-003/               ← SBV e DEA (18 aulas / 20h)
    ├── NT-TAT-001/               ← TCCC (19 aulas / 40h)
    ├── NT-TAT-002/               ← TECC (17 aulas / 32h)
    └── NT-ESC-STB-001/           ← Stop The Bleed® Instructor (12 aulas / 24h)
```

---

## Cursos Disponíveis

| Código | Curso | Nível | Módulos | Aulas | Carga |
|--------|-------|-------|---------|-------|-------|
| NT-ESC-001 | Primeiros Socorros Básico | Iniciante | 6 | 19 | 16h |
| NT-ESC-003 | SBV — Suporte Básico de Vida e DEA | Intermediário | 5 | 18 | 20h |
| NT-TAT-001 | TCCC — Tactical Combat Casualty Care | Avançado | 5 | 19 | 40h |
| NT-TAT-002 | TECC — Tactical Emergency Casualty Care | Avançado | 5 | 17 | 32h |
| NT-ESC-STB-001 | Stop The Bleed® Instructor | Certificação | 3 | 12 | 24h |

**Total: 85 aulas | 24 módulos | 132 horas de conteúdo**

---

## Trilhas Recomendadas

| Trilha | Cursos | Carga |
|--------|--------|-------|
| 🏙️ Cidadão Preparado | NT-ESC-001 → NT-ESC-003 → NT-ESC-STB-001 | 60h |
| 🛡️ Operador Tático | NT-ESC-001 → NT-ESC-003 → NT-TAT-001 → NT-TAT-002 | 108h |
| 🎓 Instrutor Completo | Todos os cursos | 132h |

---

## Padrão das Aulas (Elite)

Cada aula JSON contém:

| Campo | Descrição |
|-------|-----------|
| `objetivos` | Declarações mensuráveis de competência |
| `materiais` | Equipamentos necessários |
| `conteudo.passos` | Passo a passo detalhado com dica de instrutor e erros comuns |
| `conteudo.mnemonica` | Mnemônico oficial da técnica |
| `conteudo.alertas` | Perigos, atenções e notas críticas |
| `avaliacao.pratica` | Critérios de competência práticos |
| `avaliacao.quiz` | Quiz com gabarito e justificativa |
| `referencias` | Fontes oficiais com DOI |
| `padrao_atual` | Diretriz governante + ano |

---

## Diretrizes Monitoradas

| Organização | Diretriz | Ano | Frequência |
|-------------|----------|-----|------------|
| AHA | CPR & ECC Guidelines + Update | 2020/2023 | 2x/dia |
| ILCOR | CoSTR | 2023 | Mensal |
| CoTCCC | TCCC Guidelines | 2023 | 2x/dia |
| C-TECC | TECC Guidelines | 2023 | 2x/dia |
| ACS/ACSF | Stop The Bleed® | 2022 | Semanal |
| NAEMT | PHTLS 10ª Ed. | 2023 | Mensal |

---

## Uso no Lovable (App de Cursos)

```javascript
// Carregar índice mestre
const index = await fetch('./index.json').then(r => r.json())

// Carregar curso
const curso = await fetch(`./cursos/${cursoId}/curso.json`).then(r => r.json())

// Carregar aula
const aula = await fetch(`./cursos/${cursoId}/${aulaPath}`).then(r => r.json())
```

O campo `proxima_aula` em cada JSON permite navegação sequencial automática.

---

## Repositórios Relacionados

- [Besidion Vault](https://github.com/matheusflorindo32/besidion-vault) — Plataforma principal
- [Núcleo Tático](https://github.com/matheusflorindo32/nucleo-tatico) — Concursos e cursos
- [Tropa Científica](https://github.com/matheusflorindo32/tropa-cientifica) — IA e automação

---

**NÃO NEGOCIE COM SUA MENTE!** 🎖️

*v2.0 | 2026-05-24 | Branch: `claude/upbeat-brahmagupta-3gyeR`*