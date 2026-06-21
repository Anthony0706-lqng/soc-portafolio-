# SOC Analyst Lab - Análisis de Logs SSH

## Objetivo
Detectar ataques de fuerza bruta SSH usando herramientas nativas de Linux.

## Herramientas
`grep`, `awk`, `sort`, `uniq`

## Comando usado
```bash
grep "Failed password" auth.log | awk '{print $11}' | sort | uniq -c | sort -rn
## Objetivo
Detectar ataques de fuerza bruta SSH usando herramientas nativas de Linux.

## Herramientas
`grep`, `awk`, `sort`, `uniq`

## Comando usado
```bash
grep "Failed password" auth.log | awk '{print $11}' | sort | uniq -c | sort -rn
