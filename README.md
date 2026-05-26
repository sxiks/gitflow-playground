# Gitflow Playground

Repositorio de referencia para visualizar y practicar el flujo de trabajo Gitflow.

## Diagrama del Flujo Completo

```mermaid
gitGraph
    commit id: "Initial commit"
    branch develop
    checkout develop
    commit id: "docs: add readme"
    
    %% Flujo de Feature
    branch feature/login
    checkout feature/login
    commit id: "feat: add login logic"
    checkout develop
    merge feature/login
    
    %% Flujo de Release
    branch release/1.0.0
    checkout release/1.0.0
    commit id: "chore: prep v1.0.0"
    checkout main
    merge release/1.0.0 tag: "v1.0.0"
    checkout develop
    merge release/1.0.0
    
    %% Flujo de Hotfix
    checkout main
    branch hotfix/1.0.1
    checkout hotfix/1.0.1
    commit id: "fix: login crash"
    checkout main
    merge hotfix/1.0.1 tag: "v1.0.1"
    checkout develop
    merge hotfix/1.0.1

