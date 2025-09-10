## Objetivo
Sequência de tasks progressivas para trazer novos membros do zero ao produtivo.

**Atenção! Essas tarefas são apenas exemplos para servir de base como forma de progressão no entendimento do backend. Caso encontre dificuldades ou necessidade de mais treinamentos, tente replicar a atividade alterando os valores solicitados.**

## 📋 TASK 1: Primeiros Passos
**Meta**: Ter um primeiro contato com o backend modificando algo e ver funcionando.

### Objetivo
Adicionar campo `phoneNumber` ao modelo User e criar endpoint para atualizá-lo.

### Contexto Necessário
- Como funcionam Models em Vapor/Fluent
- Conceito de Migrations
- Estrutura de Controllers e DTOs
- Relacionamento entre Model → DTO → Controller

### Passos Detalhados

1. **Entender o User Model atual**
   ```swift
   // Estudar: Sources/Alinha_Backend/Models/User.swift
   // Entender: @Field, @ID, UserRole enum
   // Observar: relacionamento com appointments
   ```

2. **Adicionar campo phoneNumber**
   ```swift
   // No User.swift, adicionar:
   @OptionalField(key: "phone_number")
   var phoneNumber: String?
   
   // Atualizar construtor para incluir phoneNumber: String? = nil
   ```

3. **Criar migration AddPhoneNumberToUser**
   ```swift
   // Criar: Sources/Alinha_Backend/Migrations/AddPhoneNumberToUser.swift
   // Adicionar coluna phone_number na tabela TB_users
   ```

4. **Atualizar UserDTO**
   ```swift
   // Em UserDTO.swift, adicionar phoneNumber: String?
   // Criar struct UpdatePhoneNumber: Content
   ```

5. **Implementar endpoint PATCH /users/phoneNumber**
   ```swift
   // No UserController.swift
   func updatePhoneNumber(req: Request) async throws -> UserDTO
   // Validação: número não vazio, formato básico
   ```

6. **Registrar migration**
   ```swift
   // Em configure.swift, adicionar: app.migrations.add(AddPhoneNumberToUser())
   ```

### Critérios de Sucesso
- [ ] Migration executa sem erro
- [ ] Endpoint PATCH /users/phoneNumber responde corretamente
- [ ] Validação de entrada implementada (número não vazio)
- [ ] toDTO() do User incluindo phoneNumber

### Dicas
- Use o padrão dos outros campos do User como referência
- Siga a estrutura das outras migrations existentes

---

## 📋 TASK 2: Lógica de Negócio
**Meta**: Implementar lógica de negócio no projeto

### Objetivo
Implementar funcionalidade: "Mentors podem filtrar appointments por tipo (TypeAppointment)"

### Contexto Necessário
- Enum TypeAppointment existente
- Query filtering em Fluent
- Middleware de autenticação (UserMentorMiddleware)
- Request parameters e validation

### Passos Detalhados

1. **Entender TypeAppointment enum**
   ```swift
   // Estudar: Sources/Challenge7_Backend/Enum/TypeAppointment.swift
   // Ver quais tipos existem no sistema
   ```

2. **Entender relacionamentos atuais**
   ```swift
   // Estudar: Appointment.swift
   // Como funciona type: TypeAppointment?
   // Relacionamento com mentor
   ```

3. **Criar DTO para filtros**
   ```swift
   // No AppointmentDTO.swift, adicionar:
   struct FilterByType: Content {
       var type: TypeAppointment?
       var mentorId: UUID?
   }
   ```

4. **Implementar query com filtro**
   ```swift
   // No AppointmentController.swift
   func getAppointmentsByType(req: Request) async throws -> [AppointmentDTO]
   // Query builder com .filter(\.$type == type)
   // Aplicar filtro de mentor se fornecido
   ```

5. **Adicionar rota protegida**
   ```swift
   // Em routes:, adicionar:
   // authenticated.get("filter", use: getAppointmentsByType)
   ```

6. **Implementar validações**
   ```swift
   // Mentor só vê próprios appointments
   // Admin pode ver todos
   // Student não tem acesso
   ```

### Critérios de Sucesso
- [ ] GET /appointments/filter?type=VALUE funciona
- [ ] Filtro por tipo funciona corretamente
- [ ] Autorização por role implementada
- [ ] Retorna lista vazia se não encontrar

---

## 📋 TASK 3: Feature Complexa
**Meta**: Implementar sistema completo end-to-end

### Objetivo
Sistema de "Dashboard de Mentor" - Estatísticas detalhadas dos appointments

### Contexto Necessário
- Queries complexas com Fluent
- Aggregation e group by
- Date filtering
- PathAppointment e TypeAppointment enums

### Passos Detalhados

1. **Design da solução**
   ```
   GET /mentors/dashboard
   - Total appointments por type
   - Total appointments por path 
   - Appointments concluídos vs pendentes
   - Appointments por mês
   ```

2. **Criar DTOs especializados**
   ```swift
   // Criar: Sources/Alinha_Backend/DTOs/DashboardDTO.swift
   struct MentorDashboardDTO: Content {
       var totalAppointments: Int
       var appointmentsByType: [TypeStats]
       var appointmentsByPath: [PathStats]
       var completionRate: Double
       var monthlyStats: [MonthlyStats]
   }
   
   struct TypeStats: Content {
       var type: TypeAppointment
       var count: Int
   }
   
   struct PathStats: Content {
       var path: PathAppointment
       var count: Int
   }
   
   struct MonthlyStats: Content {
       var month: String
       var total: Int
       var completed: Int
   }
   ```

3. **Implementar queries complexas**
   ```swift
   // No AppointmentController.swift ou criar MentorController.swift
   func getDashboard(req: Request) async throws -> MentorDashboardDTO
   
   // Queries necessárias:
   // 1. Count total por mentor
   // 2. Group by type
   // 3. Group by path  
   // 4. Completion rate (isDone = true / total)
   // 5. Monthly aggregation
   ```

4. **Implementar autorização**
   ```swift
   // Mentor vê apenas próprio dashboard
   // Admin pode ver dashboard de qualquer mentor
   // Usar UserMentorMiddleware
   ```

5. **Adicionar validações e error handling**
   ```swift
   // Mentor existe?
   // User é mentor?
   // Handle datasets vazios
   ```

### Critérios de Sucesso
- [ ] Dashboard retorna todas as estatísticas
- [ ] Dados corretos e consistentes
- [ ] Autorização funciona (mentor vê só próprio)
- [ ] Handle edge cases (mentor sem appointments)

### Teste Manual
```bash
# Como mentor:
GET /mentors/dashboard
# Verificar se números batem com appointments reais no banco
```

---

## Autores:

Dayo Araújo - https://www.linkedin.com/in/dayo-araujo/

Carolina Sun - https://www.linkedin.com/in/carolina-sun/

Rafael Neves - https://www.linkedin.com/in/rafael-oneves/
