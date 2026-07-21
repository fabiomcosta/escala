# PRD — Escala v0.1

> Documento vivo. Iterar livremente. Decisões marcadas com ✅ foram
> fechadas na exploração. Decisões marcadas com ❓ estão em aberto.

---

## 1. Contexto e Problema

Hospitais gerenciam escalas de profissionais de saúde (enfermeiros, técnicos e auxiliares de enfermagem) de forma manual ou semi-manual — frequentemente em cadernos, planilhas e contatos telefônicos.

A dor mais aguda está na **substituição de plantões**: quando um profissional cancela, o gestor de escala precisa encontrar manualmente um substituto qualificado, geralmente por meio de ligações individuais. Esse processo consome horas do gestor e gera atrito entre as pessoas.

Objetivo do produto: digitalizar a gestão de escalas e, principalmente, **acelerar a resolução de cancelamentos**, devolvendo tempo ao gestor.

---

## 2. Solução Proposta

Sistema web **multi-tenant (SaaS)** com:

- **Interface web responsiva** (acessível também pelo navegador do celular), com dois modos: `Admin` e `Profissional`
- **Notificações one-way via WhatsApp**, com link para a web
- Lógica de **substituição por broadcast**: plantões vagos são notificados a profissionais elegíveis, com **janela de tempo** configurável e **decisão final do admin**

Não há app mobile nativo na v1.

---

## 3. Personas

### Admin (Gestor de Escala)
- Responsável por uma ou mais **unidades** de um hospital (UTI, PS, Pediatria, etc.)
- Monta a escala mensal, atribui profissionais, resolve substituições, medeia trocas
- Visão completa da(s) sua(s) unidade(s), autoridade para decisões finais
- Usuário power-user, acesso diário

### Profissional
- Enfermeiro, técnico ou auxiliar de enfermagem vinculado a uma ou mais unidades
- Tem **papel funcional interno** (`enfermeiro` / `técnico` / `auxiliar`) que impacta regras de carga horária
- Vê a própria escala, pode cancelar plantões, aceitar plantões vagos, pedir trocas e solicitar folgas
- Usuário eventual, acessa predominantemente pelo celular

---

## 4. Objetivos de Sucesso (a definir targets com a amiga)

- Reduzir **tempo médio de resolução de cancelamento** (hoje: horas; alvo sugerido: < 30min)
- Aumentar **% de substituições resolvidas via fluxo automático de broadcast**
- Aumentar **NPS** dos admins
- Atingir **adoção ativa** (X hospitais pagando, Y profissionais ativos) ❓

---

## 5. Escopo v1

### Incluído
- ✅ Multi-tenant (vários hospitais isolados)
- ✅ Múltiplas unidades por hospital, com admin escopado por unidade
- ✅ Cadastro de profissionais, unidades, qualificações
- ✅ Lista pré-cadastrada de qualificações + admin pode adicionar customizadas
- ✅ Criação de plantões com recorrência ("toda terça por 3 meses")
- ✅ Atribuição de profissionais (manual, em lote por dia da semana, em lote por seleção, copiar mês anterior)
- ✅ Múltiplas visões: calendário (default), lista, matriz
- ✅ Cancelamento de plantão pelo profissional
- ✅ Fluxo de substituição com janela configurável (default + override por plantão)
- ✅ Troca entre profissionais (peer-to-peer mediada pelo admin)
- ✅ Solicitações de folga/férias (profissional pede, admin aprova)
- ✅ Admin pode registrar férias diretamente
- ✅ Notificações via WhatsApp (one-way, com link pra web)
- ✅ Avisos soft visíveis para admin e profissional (descanso < 11h, carga horária, férias, etc.)
- ✅ UI escopada por unidade, com seletor no topo

### Fora do Escopo v1
- ❌ App mobile nativo (iOS/Android)
- ❌ Expiração automática de qualificações
- ❌ Folha de pagamento / cálculo de horas trabalhadas
- ❌ Integração com ponto eletrônico
- ❌ Notificações push nativas
- ❌ Chat interno
- ❌ Multi-idioma (apenas pt-BR)
- ❌ Relatórios avançados / BI
- ❌ Marketplace de plantões entre hospitais
- ❌ Auto-serviço de cadastro de atestados com upload

---

## 6. Conceitos-chave

| Conceito              | Definição                                                                                 |
|-----------------------|-------------------------------------------------------------------------------------------|
| **Hospital (tenant)** | Cliente SaaS. Raiz do isolamento de dados.                                                |
| **Unidade**           | Escopo operacional (UTI, PS, etc.). Toda UI é escopada por unidade.                       |
| **Profissional**      | Usuário que executa plantões. Tem papel, qualificações e vínculo a 1+ unidades.           |
| **Papel**             | `enfermeiro` / `técnico` / `auxiliar`. Internamente, afeta carga horária.                 |
| **Qualificação**      | Capacidade necessária para um plantão (ex: UTI Adulto, Neonatal). Pré-cadastrada + custom. |
| **Plantão**           | Slot de trabalho em uma unidade, com data, horário e qualificações requeridas.            |
| **Janela**            | Tempo durante o qual um plantão vago fica em broadcast.                                   |
| **Aviso (warning)**   | Alerta soft de regra de negócio. Visível para admin e profissional, não bloqueia.         |

---

## 7. Regras de Negócio

### 7.1 Qualificações
- ✅ Um profissional pode ter **múltiplas** qualificações
- ✅ Um plantão pode exigir **1+** qualificações
- ✅ Para assumir um plantão, o profissional precisa ter **TODAS** as qualificações exigidas (modelo AND)
- ✅ Lista inicial pré-cadastrada; admin pode adicionar qualificações customizadas
- ✅ Sem expiração automática na v1

### 7.2 Elegibilidade e Avisos
- ✅ Sistema **avisa, mas não bloqueia** (admin tem poder de decisão final)
- ✅ Avisos são visíveis para **ambos** (profissional E admin)
- Avisos incluem:
  - Descanso < 11h entre plantões (CLT art. 66)
  - Carga horária semanal extrapolada (regras COFEN por papel)
  - Férias/licença conflitando com a data
  - COREN não verificado (status interno)
- Avisos têm 2 camadas no sistema: hard (sempre barra) e soft (avisa). Hard inclui: profissional inativo, falta de qualificação, conflito de horário com outro plantão.

### 7.3 Substituição (Cancelamento de Plantão)
- ✅ Quando profissional cancela, plantão vira `EM_NEGOCIACAO`
- ✅ Janela começa a contar (default configurável por tenant, com override por plantão)
- Sistema identifica profissionais elegíveis:
  - Ativos
  - Possuem TODAS as qualificações exigidas
  - Sem conflito de horário
  - Sem férias/licença na data
- ✅ Notificação WhatsApp enviada para elegíveis com link para a web
- ✅ Profissionais podem tocar em "tenho interesse" na web (ordem é registrada)
- Durante a janela:
  - Admin pode escolher entre os interessados e confirmar → `AGENDADO`
  - Se a janela expirar sem escolha → `AGUARDANDO_ADMIN`
- ✅ Se a janela expirar, admin resolve manualmente com a **lista de quem foi notificado** como insumo
- ✅ Lista de interessados é ordenada por **ordem de aceite** (quem aceitou primeiro, primeiro)
- ✅ Admin pode sobrescrever avisos soft (assume responsabilidade)

### 7.4 Troca entre Profissionais
- ✅ Sempre mediada pelo admin (peers NÃO trocam direto entre si)
- ✅ Pode ser iniciada pelos dois lados:
  - "Quero seu plantão" (quem quer entrar)
  - "Quero te dar meu plantão" (quem quer sair)
- O outro profissional precisa aceitar
- ✅ Admin revisa, vê avisos soft (se houver), confirma ou recusa
- ✅ Se o alvo recusar, **nada acontece** (no-op, edge case simplificado)
- Troca NÃO passa pelo fluxo de broadcast

### 7.5 Escala e Atribuição
- ✅ Admin cria plantões (com recorrência → gera N plantões vazios)
- ✅ Atribuição é passo **separado** da criação
- ✅ Atribuição dispara notificação ao profissional (criação NÃO notifica)
- ✅ Não há "publicação" da escala
- ✅ Atribuição em lote suporta:
  - Por dia da semana + período ("todas terças de abril → Mariana")
  - Por seleção manual de plantões vazios
  - Copiar mês anterior como base

### 7.6 Férias e Afastamento
- ✅ **Não aparece** como evento na UI da escala
- ✅ Usado internamente para:
  - Não notificar profissionais em férias de plantões compatíveis
  - Gerar aviso soft se admin atribuir profissional em férias
- Formas de entrada:
  - ✅ Admin registra diretamente
  - ✅ Profissional solicita, admin aprova/recusa

### 7.7 Multi-unidade
- ✅ UI sempre escopada por **uma** unidade
- ✅ Usuário pode ter acesso a múltiplas unidades
- ✅ Seletor de unidade no topo da UI
- Admin vê só unidades que administra
- Profissional vê só unidades em que está vinculado

### 7.8 Multi-tenant
- Cada hospital é um tenant isolado
- Lista de qualificações é por tenant
- Unidades são por tenant
- Usuários são por tenant (não compartilham entre hospitais)
- Configurações (janela default, branding, etc.) são por tenant

---

## 8. Fluxos Principais

### 8.1 Admin
1. **Montar escala**: criar plantões com recorrência, atribuir em lote
2. **Visualizar escala**: alternar entre calendário, lista e matriz
3. **Resolver substituição**: ver lista de interessados (ordenada), escolher, confirmar
4. **Mediar troca**: ver pedidos de troca, validar, confirmar
5. **Aprovar folga**: ver solicitações, aprovar/recusar
6. **Gerenciar cadastros**: profissionais, qualificações custom, unidades

### 8.2 Profissional
1. **Ver minha escala**: calendário com plantões atribuídos
2. **Cancelar plantão**: dispara fluxo de substituição
3. **Aceitar plantão vago**: recebe WhatsApp → link → confirma interesse
4. **Pedir troca**: escolhe outro profissional + plantão (entrando ou saindo)
5. **Solicitar folga**: data, motivo, envia para aprovação

---

## 9. Modelo de Dados (alto nível)

```
Hospital (tenant)
├── Unidade (1..N)
│   └── Plantão (1..N)
│       ├── qualificações_requeridas (1..N)
│       └── profissional_atribuído (0..1)
│
├── Usuário (1..N)
│   ├── Admin  (escopo: 1+ unidade)
│   └── Profissional
│         ├── papel (enfermeiro | técnico | auxiliar)
│         ├── unidades (1..N)
│         └── qualificações (1..N)
│
├── Qualificação (1..N)  ← tenant-scoped
├── Janela de Substituição (config do tenant + override por plantão)
├── Solicitação de Troca (1..N)
├── Solicitação de Folga (1..N)
└── Registro de Férias / Afastamento (1..N por profissional)
```

### Status do Plantão

```
VAZIO ──(admin atribui)──▶ AGENDADO ──(profissional cancela)──▶ EM_NEGOCIACAO
                                  ▲                                    │
                                  │                                    │ (janela expira)
                                  │                                    ▼
                                  │                            AGUARDANDO_ADMIN
                                  │                                    │
                                  │                                    │ (admin escolhe)
                                  └────────────────────────────────────┘
```

---

## 10. Restrições e Compliance

### LGPD
- Dados de saúde são sensíveis — exige base legal explícita
- Política de privacidade e responsável (DPO ou indicado) documentados
- Isolamento de dados por tenant é o pilar técnico
- Direito de exportação e exclusão de dados do profissional (a detalhar)

### COFEN / CLT
- Avisos soft para descanso mínimo de 11h (CLT art. 66)
- Avisos soft para carga horária semanal conforme papel (COFEN)
- Sistema NÃO substitui o julgamento do admin / responsável técnico

---

## 11. Métricas de Sucesso (a fechar targets)

- Tempo médio de resolução de cancelamento
- % de substituições resolvidas via broadcast (sem intervenção do admin)
- Taxa de plantões preenchidos com qualificados
- NPS dos admins
- Taxa de churn de hospitais
- MAU/WAU de profissionais

---

## 12. Riscos e Mitigações

| Risco                                          | Mitigação                                                                 |
|------------------------------------------------|---------------------------------------------------------------------------|
| Resistência à mudança (admin acostumada c/ papel) | Onboarding mão-na-mão, MVP testado com a própria amiga                  |
| Dependência de provedor WhatsApp               | Isolar integração em módulo; permitir trocar de provedor                  |
| LGPD exige DPO e contratos                      | Buscar orientação jurídica cedo; DPO as-a-service para hospitais pequenos |
| Multi-tenant mal configurado vaza dados         | Testes rigorosos de isolamento; auditoria                                  |
| Escala de envio de WhatsApp                     | Rate limiting, fila, priorização                                          |

---

## 13. Perguntas em Aberto

❓ **Autenticação**: email/senha? magic link? SSO com sistema do hospital?
❓ **Provedor de WhatsApp**: API oficial? Z-API? Take Blip? Twilio?
❓ **Modelo de pricing**: mensalidade fixa? por profissional ativo? por hospital?
❓ **Onboarding de hospitais novos**: self-serve? sales-led? help da própria equipe?
❓ **Auditoria e logs**: nível de detalhe? quem vê o quê?
❓ **Histórico de longo prazo**: quanto tempo guardar? exportar?
❓ **Atestados**: upload de PDF? integração com plataforma de saúde ocupacional?
❓ **Notificações de admin**: admin recebe WhatsApp também ou só web?
❓ **Plantonista "fixo" vs "rotativo"**: o hospital tem enfermeiros exclusivos da unidade ou que rodam entre várias?
❓ **Bloqueio de aceitação por unidade**: profissional pode aceitar plantão de unidade onde não está vinculado?

---

## 14. Próximos Passos

1. Revisar este PRD com a amiga (admin real)
2. Fechar as perguntas em aberto da seção 13
3. Quebrar em `tasks.md` (escopo por sprint/etapa)
4. Validar suposições com 1-2 outros hospitais antes de generalizar
5. Prototipar o fluxo de substituição (o core do produto) o quanto antes
