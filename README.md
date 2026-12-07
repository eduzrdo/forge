<p align="center">
  <img src="icone-512.png" width="96" alt="Ícone do Forge">
</p>

<h1 align="center">Forge</h1>

<p align="center">Diário de treino para academia. Android, em teste fechado na Google Play.</p>

<p align="center">
  <img src="capa-social-1200x627.png" alt="Forge: registre cada série, veja sua força crescer">
</p>

> Este repositório apresenta o projeto. O código-fonte é privado.

## O que é

O Forge é um app para registrar treinos de musculação sem perder o ritmo: cada série com a carga e as repetições da última vez já preenchidas, sugestão de quando progredir, recorde marcado na hora e a evolução de cada exercício ao longo das semanas.

## Telas

| Treino em andamento | Treino concluído | Início |
|---|---|---|
| <img src="screenshots/01-treino.png" width="240"> | <img src="screenshots/04-treino-concluido.png" width="240"> | <img src="screenshots/02-inicio.png" width="240"> |

| Evolução do exercício | Estatísticas | Evolução corporal |
|---|---|---|
| <img src="screenshots/03-evolucao-exercicio.png" width="240"> | <img src="screenshots/06-estatisticas.png" width="240"> | <img src="screenshots/07-evolucao-corporal.png" width="240"> |

Capturas reais do app com uma conta de demonstração.

## Funcionalidades

**Durante o treino**
- Um exercício por vez, com carga e repetições da última execução de cada série
- Sugestão de progressão (subir a carga ou buscar mais repetições)
- Timer de descanso com contagem ao vivo na notificação, mesmo com a tela bloqueada
- Calculadora de anilhas, anotações por exercício, séries extras e troca de exercício
- Recorde marcado na série em que acontece

**Depois do treino**
- Resumo com duração, volume e recordes, e cards para compartilhar
- Gráfico de carga e de e1RM por exercício
- Estatísticas por semana e por mês, meta semanal e ofensiva
- Calendário de dias treinados e lista de recordes pessoais
- Evolução corporal: peso com média de 7 dias, medidas e relação cintura/altura

**Organização**
- Modelos prontos (Full Body, Push/Pull/Legs, Upper/Lower, ABCDE) com recomendação por duas perguntas
- Exercícios personalizados, reaproveitados em qualquer treino com histórico único
- Várias academias, com cargas de máquinas e polias comparadas só dentro da mesma academia
- Exclusão da conta e de todos os dados pelo próprio app

## Arquitetura

Como o produto é construído hoje. O app, em React Native com TypeScript, é minha stack de trabalho. A API e a infraestrutura foram construídas com apoio de um agente de IA sob minha direção: eu defini o que precisava, revisei e testei.

| Camada | Tecnologias |
|---|---|
| App | React Native 0.81, Expo SDK 54, Expo Router, TypeScript, Zustand, Reanimated, Gesture Handler, Notifee |
| API | NestJS, PostgreSQL, Drizzle ORM, class-validator, Zod |
| Autenticação | Firebase Auth com Google Sign-In; a API emite o próprio JWT |
| Infraestrutura | Docker Compose numa VPS, deploy pelo GitHub Actions, backup diário no Cloudflare R2 |
| Qualidade | Jest (app e API), testes da API contra PostgreSQL real no CI, Sentry nos dois lados |

## Decisões técnicas

- **Performance como requisito.** O app não pode travar no meio de uma série. Telas, listas e animações seguem regras escritas a partir de medições no aparelho; cada melhoria aprovada no teste vira regra para as próximas telas.
- **Treino que funciona sem sinal.** A sessão fica no aparelho e é enviada quando a conexão volta. O envio é idempotente (o id da sessão nasce no app), então reenviar não duplica treino.
- **Recordes honestos entre academias.** Máquinas e polias pesam diferente em cada academia. Esses exercícios comparam carga só dentro da mesma academia; pesos livres valem em qualquer lugar.
- **Leituras rápidas de histórico.** O resumo de cada exercício executado (carga válida, repetições, recorde) é calculado ao gravar, para que histórico e recordes não releiam todas as séries.
- **Design system próprio.** Identidade "tática": um único ângulo de −12° (a inclinação do monograma F), lime para ação, laranja só para conquista, números em fonte mono.
- **Release enxuto.** Build local assinado, R8 ligado e permissões que o app não usa bloqueadas no manifesto.

## Status

- Em **teste fechado** na Google Play (Android).
- Em desenvolvimento: plano de treino sugerido por IA e assinatura Premium.

## Autor

Projeto pessoal meu, de ponta a ponta: produto, design, regras de treino, app em React Native com TypeScript, testes com usuários e publicação na Google Play. A API e a infraestrutura foram construídas com apoio de um agente de IA sob minha direção e revisão.
