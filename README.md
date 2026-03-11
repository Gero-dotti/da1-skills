# DA1 Skills

Skills para Claude Code de la materia **Diseño de Aplicaciones 1**.

## Skills disponibles

| Skill | Descripción |
|-------|-------------|
| `clean-code` | Genera código C# siguiendo las prácticas del libro de Robert C. Martin |
| `test-driven-development` | Implementa funcionalidades usando el ciclo Red-Green-Refactor con MSTest |
| `refactoring` | Identifica code smells y aplica técnicas de refactoring en C# |

## Instalación

```bash
# Clonar el repo
git clone https://github.com/Gero-dotti/da1-skills.git

# Copiar cada skill a la carpeta de skills de Claude Code
cp -r da1-skills/clean-code ~/.claude/skills/
cp -r da1-skills/test-driven-development ~/.claude/skills/
cp -r da1-skills/refactoring ~/.claude/skills/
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