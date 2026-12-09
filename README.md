# nspace — CLI oficial de Neuroglia Space

`nspace` trabaja un Espacio de [Neuroglia Space](https://neuroglia.space) como una carpeta local: un archivo `.md` por página o tarea y sus imágenes o archivos en `archivos/`. Está pensado para docentes y agentes con terminal (Claude Code, T3 Code, Cursor, Gemini CLI).

Este repositorio publica los ejecutables oficiales y sus huellas `SHA256SUMS.txt`.

## Instalación

### macOS y Linux

```sh
curl -fsSL https://neuroglia.space/instalar.sh | sh
```

### Homebrew (macOS y Linux x64)

```sh
brew install neurogliasolutions/tap/nspace
```

### Windows (PowerShell)

```powershell
irm https://neuroglia.space/instalar.ps1 | iex
```

*Nota para Windows:* el ejecutable aún no cuenta con firma de código comercial, por lo que Windows Defender o SmartScreen pueden mostrar una advertencia la primera vez. Siempre puedes verificar la huella con `SHA256SUMS.txt` del lanzamiento correspondiente.

## Primeros pasos

```sh
nspace login
nspace spaces
nspace pull <SPACE_ID>
nspace validate
nspace push
```

## Para agentes de IA

La guía oficial de uso para agentes está integrada dentro del propio binario como fuente única:

```sh
nspace skill
nspace skill --install ~/.claude/skills
nspace guide app
nspace guide claves
```
