## Objetivo
Sequência de tasks progressivas para trazer novos membros do zero ao produtivo.

**Atenção! Essas tarefas são apenas exemplos para servir de base como forma de progressão no entendimento do backend. Caso encontre dificuldades ou necessidade de mais treinamentos, tente replicar a atividade alterando os valores solicitados.**

## 📋 TASK 1: Primeira Vitória
**Meta**: Ter um primeiro contato com o backend modificando algo e ver funcionando.

### Objetivo
Adicionar um novo campo `bio` ao modelo User e criar endpoint para atualizá-lo.

### Contexto Necessário
- Como funcionam Models em Vapor
- Conceito de Migrations
- Estrutura básica de Controllers

### Passos Detalhados

1. **Entender o User Model atual**
   ```swift
   // Estudar: Sources/Alinha_Backend/Models/User.swift
   // Entender: @Field, @ID, relacionamentos
   ```

2. **Adicionar campo bio**
   ```swift
   // No User.swift, adicionar:
   @Field(key: "bio")
   var bio: String?
   ```

3. **Criar migration**
   ```swift
   // Criar: Sources/Alinha_Backend/Migrations/AddBioToUser.swift
   // Adicionar coluna bio na tabela users
   ```

4. **Atualizar UserDTO**
   ```swift
   // Adicionar bio no UserDTO.swift
   ```

5. **Criar endpoint PATCH /users/:id/bio**
   ```swift
   // No UserController.swift
   func updateBio(req: Request) async throws -> UserDTO
   ```

### Critérios de Sucesso
- [ ] Migration executa sem erro
- [ ] Endpoint responde corretamente
- [ ] Teste manual com Insomnia funciona
- [ ] Code review aprovado


