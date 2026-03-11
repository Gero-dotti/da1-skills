# DA1 Skills

Skills para Claude Code de la materia **Diseño de Aplicaciones 1**.

## Skills disponibles

| Skill | Descripción |
|-------|-------------|
| `clean-code` | Genera código C# siguiendo las prácticas del libro de Robert C. Martin |
| `tdd` | Implementa funcionalidades usando el ciclo Red-Green-Refactor con MSTest |
| `refactoring` | Identifica code smells y aplica técnicas de refactoring en C# |

## Instalación

```bash
claude skills install https://github.com/tu-usuario/da1-skills/tree/main/clean-code
claude skills install https://github.com/tu-usuario/da1-skills/tree/main/tdd
claude skills install https://github.com/tu-usuario/da1-skills/tree/main/refactoring
```

## Estructura

```
da1-skills/
├── clean-code/
│   └── SKILL.md
├── tdd/
│   └── SKILL.md
└── refactoring/
    └── SKILL.md
```