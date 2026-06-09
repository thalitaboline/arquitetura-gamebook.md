# Arquitetura do Gamebook Educacional

## Diagrama de Contexto (C4)

```mermaid
flowchart TD

U[Usuário]

P[Professor]

G[Gamebook Educacional]

GA[Google Auth]

S[Supabase]

V[Vercel]

GH[GitHub]

U -->|Joga| G

P -->|Acompanha| G

G -->|Login| GA

G -->|Salva progresso| S

GH -->|Deploy| V

V -->|Hospeda| G
```
