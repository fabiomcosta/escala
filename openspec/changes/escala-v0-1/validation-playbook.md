# Playbook de Validação — Conversa com a Admin (sua amiga)

> Material de apoio pra conduzir a conversa. Não é pra ela ler —
> é pra **você** usar enquanto conversa com ela. Anote as respostas,
> principalmente as que te surpreenderem.

---

## Antes da conversa

- Lembre ela que o objetivo é **entender o trabalho dela hoje**, não vender a ideia
- Explique que não existe versão "certa" — você quer saber como ela realmente faz
- Diga que pode ser 1h a 1h30, com pausa
- Ofereça um café ☕ (irrelevante em texto, mas importante na vida real)

---

## Roteiro por blocos

### Bloco 1 — O dia a dia dela hoje (10min)

Perguntas abertas, sobre o passado. Sem falar do sistema ainda.

1. "Me conta como é uma segunda-feira típica pra você. O que você faz de manhã?"
2. "Como você monta a escala do mês? Quanto tempo leva?"
3. "Qual parte do seu trabalho você **mais odeia**? O que come seu tempo?"
4. "Tem alguma coisa que você faz 'no improviso' que não é jeito oficial de fazer?"

→ Objetivo: entender o fluxo real (não o oficial) e a dor real (não a que ela "deveria" sentir).

### Bloco 2 — O pesadelo do cancelamento (15min) ⭐ o mais importante

Esse é o coração do produto. Capricha aqui.

5. "Me conta a última vez que uma enfermeira cancelou um plantão. O que aconteceu? Passo a passo."
6. "Quanto tempo isso consumiu? Em minutos / horas, quanto?"
7. "Você ligou pra quantas pessoas até resolver?"
8. "Já aconteceu de você não conseguir substituir? O que você fez?"
9. "Quando **você** precisa cancelar o plantão de alguém (ex: cobertura interna, atestado), como funciona?"
10. "Quando **você** descobre que uma pessoa não pode (ex: chega atrasada, falta), como você lida?"

→ Objetivo: validar que a dor existe, dimensioná-la, e descobrir nuances (ex: "na verdade nem sempre eu ligo, às vezes eu sei de cor quem está livre").

### Bloco 3 — A troca entre pessoas (10min)

11. "Com que frequência as enfermeiras trocam plantão entre elas?"
12. "Como isso acontece hoje? Combinam entre si e te avisam? Você precisa aprovar?"
13. "Você já se arrependeu de uma troca? Por quê?"

→ Objetivo: validar o modelo de "troca mediada pelo admin". Se na prática elas já trocam direto, talvez a mediação seja fricção desnecessária.

### Bloco 4 — Férias e afastamento (10min)

14. "Como você lida com férias? Avisa com quanto tempo de antecedência? Você planeja junto com a escala?"
15. "Quando alguém entra de atestado, como você fica sabendo? Quanto tempo pra resolver?"
16. "Já aconteceu de alguém estar de férias e você só descobrir quando ela 'faltou' no plantão?"

→ Objetivo: entender se o modelo "férias invisível na UI, só bloqueia aceitação" funciona. Talvez a amiga queira **ver** as férias dos profissionais na escala dela, mesmo que isso não seja exibido pros profissionais.

### Bloco 5 — A construção da escala (10min)

17. "Você monta a escala padrão (todo mês se repete) e ajusta, ou monta do zero todo mês?"
18. "Você tem um padrão tipo 'terça é sempre X, quinta é sempre Y' ou varia?"
19. "Já aconteceu de você montar a escala, publicar, e **depois** descobrir que não vai dar certo? Com que frequência?"

→ Objetivo: validar o modelo de "criar com recorrência + atribuir em lote". Talvez ela só crie a estrutura mensal e vá atribuindo aos poucos — isso muda a UX.

### Bloco 6 — As perguntas difíceis (15min)

Aqui você introduz a ideia do sistema. Seja honesto, não vende.

20. **Mostre o desenho do fluxo de substituição** (mais abaixo). Pergunte: "isso faz sentido pra você? O que mudaria?"
21. "Se eu te desse isso amanhã, o que ia te atrapalhar? O que ia te deixar com medo?"
22. "Sua chefia / TI do hospital ia aprovar um sistema desses? Tem algum bloqueio que você já antecipa?"
23. "WhatsApp é o canal certo pra te notificar e notificar as enfermeiras, ou você acha que tem coisa melhor?"
24. "Se você pudesse ter UMA feature mágica que **não** é a substituição automática, qual seria?"

→ Objetivo: descobrir resistências, bloqueios políticos, e oportunidades não mapeadas.

### Bloco 7 — Pra outras amigas (5min)

25. "Você conhece outras pessoas na mesma função em outros hospitais? Elas teriam o mesmo problema?"
26. "Se isso virasse um produto pago, quanto você acha que faz sentido cobrar por mês? Por hospital?"

→ Objetivo: validar a tese de SaaS multi-tenant com a realidade do mercado.

---

## Visual pra levar impresso (ou rabiscar no papel)

O fluxo core. Mostra o que o admin e a enfermeira **veriam** em cada momento:

```
   HOJE (o que ela faz hoje)
   ═══════════════════════════════════════════

   Enfermeira liga/caminha até a sua mesa:
     "Não consigo terça"
            │
            ▼
   Admin anota no caderno
            │
            ▼
   Admin folheia a escala, lembra quem pode
            │
            ▼
   Admin liga pra 3-5 enfermeiras
            │
            ▼
   Primeira que aceita → Admin reescreve o caderno
            │
            ▼
   ~30min-2h depois, tá resolvido
```

```
   COM O SISTEMA (o que ela passaria a fazer)
   ═══════════════════════════════════════════

   Enfermeira clica "cancelar" no celular
            │
            ▼
   Sistema notifica via WhatsApp as
   enfermeiras qualificadas
            │
            ▼
   1ª interessada clica no link e confirma
            │
            ▼
   Admin recebe notificação na web:
     "ACEITE: Carla (há 3 min)
      ACEITE: Jéssica (há 1 min) [⏰ 1h restantes]
      Plantão: terça 19h-07h, UTI Adulto
      [Confirmar Carla]  [Ver detalhes]  [Rejeitar todas]"
            │
            ▼
   Admin clica "Confirmar Carla" → fim
            │
            ▼
   ~5min depois, tá resolvido
```

```
   SE NINGUÉM ACEITAR NA JANELA
   ═════════════════════════════════════

   Admin recebe:
     "⏰ Janela expirou, sem aceite
      Notificadas: 4 enfermeiras (nenhuma respondeu)
      Plantão: terça 19h-07h, UTI Adulto
      [Resolver agora]"
            │
            ▼
   Admin entra em contato como fazia antes,
   mas com a lista de quem **foi notificada**
   como insumo
```

---

## Como capturar as respostas

Sugestão: **grave o áudio** (com permissão). Depois você transcreve os pontos-chave em um arquivo `feedback-amiga.md` dentro deste change.

O que **vale anotar** na hora (ou logo depois):
- ❗ Surpresas (coisas que você não tinha pensado)
- 🟡 Pontos onde ela hesitou ou repetiu ("não sei se isso...")
- 🟢 Confirmações fortes (coisas que ela falou com convicção)
- 🔴 Bloqueios (coisas que ela disse "no meu hospital não dá")
- ❓ Termos próprios dela (palavras que ela usa — provavelmente devem ir pra UI)

---

## Depois da conversa

1. Atualizar `proposal.md` com o que mudou / se confirmou
2. Fechar perguntas em aberto da seção 13 que ela respondeu
3. Se ela levantou features novas, avaliar se entra na v1 ou v2
4. Considerar fazer **um segundo encontro** pra ela ver um protótipo das telas
