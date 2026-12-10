<p align="center">
  <img src="./portada.svg" width="100%" alt="Caso: agente de WhatsApp. Cuatro iconos en puntos blancos sobre negro: mensaje, revisa reglas, contesta o pasa a una persona, y cita.">
</p>

Una clínica de fisioterapia y podología recibía casi todos sus pacientes por WhatsApp y contestaba cada chat a mano. Construí un agente con IA que responde lo que sí puede responder y pasa a una persona todo lo demás. Antes de que hable con un solo paciente, lo pongo a prueba en un laboratorio.

> Este repo es una vitrina: no tiene código ni las instrucciones del agente. Los chats de abajo son **inventados y maquetados** con una clínica de ejemplo, **Clínica Aurora (ficticia)**. Muestran lo que piden las reglas del agente; no son conversaciones grabadas.
>
> Todos los datos son inventados.

## El problema

- **Las mismas preguntas todo el día.** Precio, horario, dirección. Cada una esperaba a que alguien tuviera el celular libre.
- **Un bot que se equivoca cuesta más que no tener bot.** Si promete un horario que ya está ocupado, o le dice a alguien que perdió su anticipo, el problema cae en recepción.
- **Las reglas de la clínica vivían en la cabeza del equipo.** Tolerancias, anticipos, quién se atiende y quién no.

## Qué construí

- **Un agente que contesta dentro de las reglas.** Precios, horarios, preparación y dudas frecuentes, con el tono de la clínica.
- **Pasar a humano como regla, no como falla.** Toda cita con día u hora, cambio, cancelación, foto o comprobante va a una persona, con el motivo escrito para recepción.
- **Un laboratorio antes de encenderlo.** Casos reales anonimizados y casos difíciles inventados, calificados con una rúbrica sacada de las reglas de recepción.
- **Flujos de apoyo.** Recordatorios, seguimiento, encuesta y avisos de error al equipo.

## Cómo se conecta

```mermaid
flowchart LR
  P([Paciente]) -->|WhatsApp| M[WhatsApp Cloud API]
  M --> N[n8n]
  N --> A[Agente IA]
  A --> R{¿Lo puede contestar con las reglas?}
  R -->|sí| T[Responde]
  T --> P
  R -->|no| H[Pasa a una persona · panel]
  H --> AG[Agenda y anticipo]
```

## Chats

| | |
|---|---|
| **Precio y horario**: contesta solo | **Pide un horario**: va a recepción |
| <img src="capturas/01-precio.png" width="300" alt="Chat inventado: el agente da precio y horario y pide nombre y día"> | <img src="capturas/02-cita.png" width="300" alt="Chat inventado: el paciente pide jueves a las 5 y el agente lo pasa a recepción"> |
| **Quiere cambiar su cita**: no habla del anticipo | **Manda una foto**: no adivina |
| <img src="capturas/03-cambio.png" width="300" alt="Chat inventado: la paciente cambia su cita y el agente ofrece otro día sin mencionar el anticipo"> | <img src="capturas/04-foto.png" width="300" alt="Chat inventado: el paciente manda una foto y el agente agradece y pasa a una persona"> |

## Lo que encontró el laboratorio

En una simulación de 17 conversaciones apareció un riesgo: cuando alguien quería cambiar su cita a pocas horas, el agente podía repetir la política de anticipo no reembolsable. Sonaba a regaño y decidía algo que le toca al equipo. La regla quedó así: **no mencionar el anticipo, ofrecer otro día y pasar a una persona** (chat 3).

El mismo laboratorio encontró 15 huecos en las instrucciones del agente, entre ellos qué hacer con fotos y audios, cómo responder a un insulto y cuándo preguntar si la persona ya había visitado la clínica.

## En números

| | |
|---:|---|
| **82** | casos de laboratorio: 60 de chats reales anonimizados y 22 difíciles inventados |
| **15** | huecos encontrados en las instrucciones del agente |
| **105** | chequeos automáticos de la lógica de los flujos, en verde |
| **11** | flujos de n8n |
| **≥ 90 %** | de casos aprobados y 0 fallas graves: la meta para encenderlo |

## Stack

n8n · PostgreSQL · API de WhatsApp Cloud (Meta) · Claude (IA) · Python (laboratorio) · Docker

## Estado

En laboratorio: todavía no habla con pacientes.

<p align="center"><sub>☕ hecho de noche en México</sub></p>
