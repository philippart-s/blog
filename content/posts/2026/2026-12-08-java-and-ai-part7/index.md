---
title: "☕️ Java à l'ère de l'IA 🤖 - partie 7 : agents (1/2)"
description: "Never send a human to do a machine's job. ©Agent Smith"
link: /2026-12-08-java-and-ai-part7
image: cover.png
tags:
  - Java
  - IA
  - Code
  - Agents
author: wildagsx
---

🏴󠁧󠁢󠁥󠁮󠁧󠁿 You can find the English version of this article [here]({site.url}2026-12-08-java-and-ai-part7-en) 🏴󠁧󠁢󠁥󠁮󠁧󠁿.

## TL;DR
> 🧩 Septième article de la série sur l'IA dans vos applications Java ☕️, et premier des deux consacrés aux **agents**.  
> 🤷 Plutôt qu'un seul prompt qui sait tout faire, on répartit le travail entre plusieurs agents spécialisés : un rôle, des données et un format de réponse chacun.  
> 🧠 Le principe : dans sa forme la plus simple, un agent, c'est un prompt système à lui et un appel au modèle séparé. Ici, c'est **le code** qui décide de l'ordre des agents et de ce que chacun reçoit : c'est un _workflow_.  
> 🙈 Ce qui est prévisible l'est jusque dans ses erreurs : le dernier agent ne connaît pas la liste des salles, et ne peut donc pas en proposer une autre.  
> ☕️ Le même use case est implémenté du plus bas niveau au plus haut : Bash, Java pur, le SDK OpenAI, LangChain4j, Quarkus et Spring AI.  
> 🐙 Tous les exemples utilisent [AI Endpoints](https://www.ovhcloud.com/en/public-cloud/ai-endpoints/) d'OVHcloud et sont disponibles [ici](https://github.com/philippart-s/java-ai-area-blog).

<br/>

# 📜 Introduction

Petit rappel des épisodes précédents : cet article fait partie d'une série d'articles visant à expliquer comment intégrer de l'IA dans les applications que nous développons en Java ☕️.
Après les bases ([partie 1](/blog/2026-07-21-java-and-ai-part1)), la mémoire ([partie 2](/blog/2026-08-03-java-and-ai-part2) et [partie 3](/blog/2026-08-27-java-and-ai-part3)), le RAG ([partie 4](/blog/2026-10-28-java-and-ai-part4)), le function calling ([partie 5](/blog/2026-11-16-java-and-ai-part5)) et MCP ([partie 6](/blog/2026-12-02-java-and-ai-part6)), on attaque le sujet à la mode : les **agents** 🤖.

Le sujet étant vaste, il sera traité en deux articles :
 - dans celui-ci, l'enchaînement des agents est écrit dans le code : c'est un **workflow**
 - dans le suivant, un agent **superviseur** décidera lui-même quel agent appeler, et avec quoi

# 🤷 Mais pourquoi des agents ?

Jusqu'ici, notre chatbot n'avait qu'un seul prompt système (`provide a concise answer`), et c'est à lui que l'on posait toutes les questions.
Ça fonctionne tant que la question est simple, mais imaginons celle-ci, posée par l'organisatrice ou l'organisateur d'une conférence : _on attend 300 personnes pour le talk sur les compilateurs quantiques, sa salle est-elle assez grande, et sinon, que proposez-vous ?_

Pour y répondre, il faut :
 1. trouver le talk dans le programme, et sa salle
 2. trouver la capacité de cette salle dans la liste des salles
 3. comparer avec le nombre de personnes attendues, et proposer une solution

On pourrait tout mettre dans un seul prompt : le programme, les salles et la question.
Mais plus on en demande à un seul prompt, plus il est difficile de le faire évoluer, de comprendre où il se trompe et de le tester.
C'est la même logique que pour notre code : on préfère des classes qui ne font qu'une chose, et qui la font bien 😉.

L'idée est donc de découper le travail entre plusieurs **agents** spécialisés, chacun avec son rôle, ses données et son format de réponse.

> ℹ️ Le terme _agent_ est utilisé à toutes les sauces en ce moment 😅. Dans cet article, je reprends la distinction faite par Anthropic dans [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) : dans un **workflow**, c'est le code qui orchestre les appels au modèle selon un chemin écrit à l'avance ; dans un **agent** au sens strict, c'est le modèle qui décide de la suite. Cet article traite du premier cas, l'enchaînement le plus simple, appelé _prompt chaining_.

# 🔎 Comment ça fonctionne ?

Première chose à comprendre : **dans sa forme la plus simple, un agent, c'est un prompt système qui lui est propre et un appel au modèle séparé** ⚠️.
Il n'y a pas de magie, pas de nouvelle API côté modèle : chaque agent est un appel à `/chat/completions` comme ceux que l'on fait depuis la [partie 1](/blog/2026-07-21-java-and-ai-part1), avec une conversation qui repart de zéro.

Forme la plus simple, car en pratique un agent embarque tout ce qu'on a vu dans cette série, au service de sa tâche à lui :
 - 🧠 de la mémoire ([partie 2](/blog/2026-08-03-java-and-ai-part2) et [partie 3](/blog/2026-08-27-java-and-ai-part3))
 - 📜 des données, apportées par du RAG ([partie 4](/blog/2026-10-28-java-and-ai-part4))
 - 🛠️ des outils, locaux avec le function calling ([partie 5](/blog/2026-11-16-java-and-ai-part5)) ou distants avec MCP ([partie 6](/blog/2026-12-02-java-and-ai-part6))

Il peut même boucler sur ses outils jusqu'à estimer avoir sa réponse : c'est le pattern ReAct.
Si vous voulez creuser, j'ai détaillé ma définition d'un agent et les différentes façons de les orchestrer dans [L'IA et ses agents, comment ça marche ?](/blog/2026-01-22-ai-agents), et la boucle ReAct dans [Apprendre à son agent à réfléchir avec le pattern ReAct](/blog/2026-02-22-react-agent) 🤓.
Dans cet article, on garde volontairement des agents minimalistes, pour se concentrer sur une seule chose : leur enchaînement.

Pour notre question, on a trois agents :
 - 🔎 `sessionFinder` : il connaît le programme de la conférence, et répond avec une ligne au format `titre | speaker | salle | créneau`
 - 📐 `roomAnalyst` : il connaît la liste des salles, et répond avec la capacité de celle qu'on lui demande
 - 💡 `advisor` : il ne connaît rien, il reçoit les réponses des deux autres et le nombre de personnes attendues, et conclut

C'est notre code qui les appelle, l'un après l'autre, et qui décide de ce que chacun reçoit : la réponse du premier sert à construire la question du deuxième, et les deux réponses servent à construire celle du troisième.
Le modèle, lui, ne choisit jamais la suite.

## 🌊 Les données

Pour l'exemple, on utilise le programme d'une conférence imaginaire, le DevFest Atlantide 2027, décrit dans deux fichiers Markdown : [sessions.md](https://github.com/philippart-s/java-ai-area-blog/blob/main/documents/agents/sessions.md) et [rooms.md](https://github.com/philippart-s/java-ai-area-blog/blob/main/documents/agents/rooms.md).
Ils sont suffisamment petits pour être copiés en entier dans le prompt système des agents.
C'est un choix pour garder l'exemple lisible, pas une règle : rien n'empêcherait `sessionFinder` d'interroger une base vectorielle ([partie 4](/blog/2026-10-28-java-and-ai-part4)), ou `roomAnalyst` d'appeler un outil `findFreeRooms` ([partie 5](/blog/2026-11-16-java-and-ai-part5)) ou un serveur MCP ([partie 6](/blog/2026-12-02-java-and-ai-part6)).

Voici les salles :

{|
```markdown
# DevFest Atlantide 2027 — Rooms

The Palais des Abysses has four rooms. Seating is theatre style everywhere
except Abyss, which is laid out with tables.

## Nautilus

- Capacity: 180 seats
- Main stage: the opening keynote is held here
- Recorded, live captions

## Coral

- Capacity: 420 seats
- The largest room of the venue
- Recorded, live captions, hybrid streaming
- Also serves as the lunch hall, from 12:15 to 14:00 on both days

## Lagoon

- Capacity: 250 seats
- Recorded, no captions

## Abyss

- Capacity: 90 seats
- Workshop room, tables and power sockets
- Not recorded
```
|}

Et le talk qui nous intéresse, dans le programme :

{|
```markdown
## Compiling for the Quantum Edge

- Speaker: Maya Okonkwo
- Room: Nautilus
- Slot: Thursday 14 October, 09:30 – 10:20
```
|}

Vous l'aurez remarqué, la salle Nautilus ne fait que 180 places, mais la salle Coral en fait 420 😉.

> ⚠️ La conférence étant imaginaire, chaque prompt système interdit au modèle d'utiliser ses propres connaissances. Sans cette consigne, il invente sans sourciller un programme tout à fait plausible.

# 🖥️ La base : Bash

Comme pour les articles précédents, on commence avec `curl` et `jq`, pour bien voir que nos agents ne sont que des appels au modèle.

{|
```bash
#!/usr/bin/env bash
#
# Agent workflow example calling OVHcloud AI Endpoints (gpt-oss-120b).
#
# Three specialised agents answer one question, one after the other. An agent is
# nothing more than a system prompt of its own and a separate call to the model:
# sessionFinder reads the programme, roomAnalyst reads the room list, advisor
# concludes. The chaining is written here, in the script: each agent receives
# exactly what the code decides to hand it, and the model never chooses what
# happens next. Needs curl and jq.
#
# The two markdown files are small enough to be pasted whole into the prompts,
# so there is no retrieval and no tool call anywhere in this script.
#
# Docs: https://www.ovhcloud.com/en/public-cloud/ai-endpoints/catalog/gpt-oss-120b/
# Docs: https://www.anthropic.com/engineering/building-effective-agents

set -a
source "$(dirname "$0")/../.env"
set +a

ENDPOINT="https://oai.endpoints.kepler.ai.cloud.ovh.net/v1/chat/completions"
MODEL="gpt-oss-120b"

QUESTION="We expect 300 people for the talk about quantum compilers.
Is its room big enough, and if not, what do you suggest?"

# What the code extracts from the question to feed the first agent. Pulling these
# out by hand is the point: in this script nothing is decided at runtime.
TOPIC="quantum compilers"
EXPECTED=300

# The knowledge of the agents, read from disk and pasted into their system prompt.
DOCUMENTS="$(dirname "$0")/../documents/agents"
SESSIONS=$(cat "$DOCUMENTS/sessions.md")
ROOMS=$(cat "$DOCUMENTS/rooms.md")

# One system prompt per agent: the role, the format expected, and the data. The
# ban on outside knowledge matters — the conference is fictional and the model
# will happily invent a plausible programme if it is not told to abstain.
SESSION_FINDER="You are the session finder of a conference programme.
Use only the programme below, never your own knowledge.
Answer with a single line and nothing else: title | speaker | room | slot

PROGRAMME:
$SESSIONS"

ROOM_ANALYST="You are the room analyst of a conference venue.
Use only the room list below, never your own knowledge.
Answer in one short sentence of plain text, and always give the figures.

ROOMS:
$ROOMS"

ADVISOR="You are advising the organiser of a conference.
Use only the facts given in the message, never your own knowledge.
Answer in two or three sentences. If a fact you would need is not in the
message, say that it is missing rather than guessing it."

# Sends one system prompt and one user message, and prints the answer.
ask() {
  jq -n --arg model "$MODEL" --arg system "$1" --arg user "$2" '{
    model: $model,
    messages: [
      { role: "system", content: $system },
      { role: "user", content: $user }
    ]
  }' | curl -s "$ENDPOINT" \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer ${OVH_AI_ENDPOINTS_ACCESS_TOKEN}" \
    -d @- | jq -r '.choices[0].message.content'
}

# Calls one agent. The banner and the input go to stderr, the answer to stdout,
# so that the caller can capture it and pass it on to the next agent.
agent() {
  {
    echo "===== 🧩 AGENT $1 🧩 ====="
    echo "→ $3"
  } >&2

  ask "$2" "$3"
}

echo "===== ❓ QUESTION ❓ ====="
echo "$QUESTION"
echo

# 1) First agent: the topic in, one line out. The pipe-separated format is what
#    makes the next step possible — the script has to read the answer, not just
#    display it.
SESSION=$(agent "sessionFinder" "$SESSION_FINDER" "$TOPIC")
echo "← $SESSION"
echo

# 2) The handoff. The room name is cut out of the first answer and becomes the
#    question of the second agent, which knows nothing about the first one.
ROOM=$(echo "$SESSION" | cut -d'|' -f3 | sed 's/^ *//; s/ *$//')
ROOM_FACTS=$(agent "roomAnalyst" "$ROOM_ANALYST" "What is the capacity of the $ROOM room?")
echo "← $ROOM_FACTS"
echo

# 3) Last agent: it sees the two answers and the expected attendance, and nothing
#    else. Nobody asked for the list of the other rooms, so it cannot suggest one.
BRIEF="Session: $SESSION
Room: $ROOM_FACTS
Expected attendance: $EXPECTED people

Is the room big enough? If not, what do you suggest?"

ANSWER=$(agent "advisor" "$ADVISOR" "$BRIEF")
echo

echo "===== 🤖 ANSWER 🤖 ====="
echo "$ANSWER"
```
|}

 - lignes 25 et 26 : la question posée
 - lignes 30 et 31 : ce que le code extrait de la question pour le premier agent. On le fait à la main, volontairement : dans ce script, rien n'est décidé à l'exécution
 - lignes 34 à 36 : la lecture des deux fichiers Markdown
 - lignes 41 à 46 : le prompt système de `sessionFinder`, avec le programme. Le format d'une ligne, séparée par des `|`, est imposé : le script va devoir lire cette réponse, pas seulement l'afficher
 - lignes 48 à 53 : le prompt système de `roomAnalyst`, avec la liste des salles
 - lignes 55 à 58 : le prompt système d'`advisor`, qui n'a aucune donnée et doit dire s'il lui manque une information plutôt que de l'inventer
 - lignes 61 à 72 : l'appel au modèle, avec un message système et un message utilisateur. Rien n'est conservé d'un appel à l'autre : chaque agent repart d'une conversation vide
 - lignes 76 à 83 : l'appel d'un agent. La bannière part sur la sortie d'erreur et la réponse sur la sortie standard, pour pouvoir la récupérer dans une variable
 - ligne 92 : le premier agent reçoit le sujet du talk
 - ligne 98 : le passage de relais : on découpe la réponse du premier agent pour en extraire la salle (le troisième champ)
 - ligne 99 : le deuxième agent reçoit une question construite avec cette salle
 - lignes 105 à 109 : le message du troisième agent, construit avec les deux réponses précédentes et le nombre de personnes attendues
 - ligne 111 : le troisième agent

Et voici le résultat :

{|
```text
===== ❓ QUESTION ❓ =====
We expect 300 people for the talk about quantum compilers.
Is its room big enough, and if not, what do you suggest?

===== 🧩 AGENT sessionFinder 🧩 =====
→ quantum compilers
← Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20

===== 🧩 AGENT roomAnalyst 🧩 =====
→ What is the capacity of the Nautilus room?
← The Nautilus room has a capacity of 180 seats.

===== 🧩 AGENT advisor 🧩 =====
→ Session: Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20
Room: The Nautilus room has a capacity of 180 seats.
Expected attendance: 300 people

Is the room big enough? If not, what do you suggest?

===== 🤖 ANSWER 🤖 =====
No, the Nautilus room’s 180‑seat capacity falls short of the expected 300 attendees. I recommend moving the session to a larger venue, or splitting it into two parallel slots (or offering a live‑stream overflow space) so all participants can be accommodated.
```
|}

Chaque agent fait son travail : le premier trouve le talk et sa salle, le deuxième la capacité de la salle, et le troisième conclut que 180 places, c'est trop peu pour 300 personnes 🎉.
Par contre, il ne propose qu'une « salle plus grande » sans dire laquelle : on y reviendra 😉.

Pour voir le source complet de cet exemple, c'est [ici](https://github.com/philippart-s/java-ai-area-blog/blob/main/00_bash/00.07_AgentWorkflow.sh) 📜.

#### 📽️ Voyons ça en action !
<video controls class="video-centered">
  <source src="bash-agent-workflow.mov" type="video/quicktime">
</video>

# ☕️ Java

## ✍️ Pure Java

Passons à la version Java sans librairie, avec le `HttpClient` du JDK et Jackson.

{|
```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 26+
//DEPS com.fasterxml.jackson.core:jackson-databind:2.22.4
//
// Agent workflow example calling OVHcloud AI Endpoints (gpt-oss-120b),
// with the JDK HttpClient and Jackson.
//
// Three specialised agents answer one question, one after the other. An agent is
// nothing more than a system prompt of its own and a separate call to the model:
// sessionFinder reads the programme, roomAnalyst reads the room list, advisor
// concludes. The chaining is written here, in the program: each agent receives
// exactly what the code decides to hand it, and the model never chooses what
// happens next.
//
// The two markdown files are small enough to be pasted whole into the prompts,
// so there is no retrieval and no tool call anywhere in this program.
//
// Docs: https://www.ovhcloud.com/en/public-cloud/ai-endpoints/catalog/gpt-oss-120b/
// Docs: https://www.anthropic.com/engineering/building-effective-agents

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;

import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

final String ENDPOINT = "https://oai.endpoints.kepler.ai.cloud.ovh.net/v1/chat/completions";
final String MODEL = "gpt-oss-120b";

// The token is read from OVH_AI_ENDPOINTS_ACCESS_TOKEN, exported by run.sh from .env.
final String TOKEN = System.getenv("OVH_AI_ENDPOINTS_ACCESS_TOKEN");

final ObjectMapper MAPPER = new ObjectMapper();
final HttpClient CLIENT = HttpClient.newHttpClient();

void main() throws Exception {
    var question = """
            We expect 300 people for the talk about quantum compilers.
            Is its room big enough, and if not, what do you suggest?""";

    // What the code extracts from the question to feed the first agent. Pulling
    // these out by hand is the point: in this program nothing is decided at runtime.
    var topic = "quantum compilers";
    var expected = 300;

    // The knowledge of the agents, read from disk and pasted into their system
    // prompt. Relative to the current directory: run.sh cd's into this directory.
    var documentsDir = Path.of("..", "documents", "agents");
    var sessions = Files.readString(documentsDir.resolve("sessions.md"));
    var rooms = Files.readString(documentsDir.resolve("rooms.md"));

    // One system prompt per agent: the role, the format expected, and the data. The
    // ban on outside knowledge matters — the conference is fictional and the model
    // will happily invent a plausible programme if it is not told to abstain.
    var sessionFinder = """
            You are the session finder of a conference programme.
            Use only the programme below, never your own knowledge.
            Answer with a single line and nothing else: title | speaker | room | slot

            PROGRAMME:
            %s""".formatted(sessions);

    var roomAnalyst = """
            You are the room analyst of a conference venue.
            Use only the room list below, never your own knowledge.
            Answer in one short sentence of plain text, and always give the figures.

            ROOMS:
            %s""".formatted(rooms);

    var advisor = """
            You are advising the organiser of a conference.
            Use only the facts given in the message, never your own knowledge.
            Answer in two or three sentences. If a fact you would need is not in the
            message, say that it is missing rather than guessing it.""";

    IO.println("===== ❓ QUESTION ❓ =====");
    IO.println(question);
    IO.println();

    // 1) First agent: the topic in, one line out. The pipe-separated format is what
    //    makes the next step possible — the program has to read the answer, not
    //    just display it.
    var session = agent("sessionFinder", sessionFinder, topic);
    IO.println("← " + session);
    IO.println();

    // 2) The handoff. The room name is cut out of the first answer and becomes the
    //    question of the second agent, which knows nothing about the first one.
    var room = session.split("\\|")[2].trim();
    var roomFacts = agent("roomAnalyst", roomAnalyst, "What is the capacity of the " + room + " room?");
    IO.println("← " + roomFacts);
    IO.println();

    // 3) Last agent: it sees the two answers and the expected attendance, and
    //    nothing else. Nobody asked for the list of the other rooms, so it cannot
    //    suggest one.
    var brief = """
            Session: %s
            Room: %s
            Expected attendance: %d people

            Is the room big enough? If not, what do you suggest?"""
            .formatted(session, roomFacts, expected);

    var answer = agent("advisor", advisor, brief);
    IO.println();

    IO.println("===== 🤖 ANSWER 🤖 =====");
    IO.println(answer);
}

// Calls one agent: prints the banner and what it receives, returns its answer so
// that the caller can pass it on to the next agent.
String agent(String name, String systemPrompt, String userMessage) throws Exception {
    IO.println("===== 🧩 AGENT " + name + " 🧩 =====");
    IO.println("→ " + userMessage);

    return ask(systemPrompt, userMessage);
}

// Sends one system prompt and one user message, and returns the answer. Nothing
// is kept between two calls: each agent starts from an empty conversation.
String ask(String systemPrompt, String userMessage) throws Exception {
    var body = MAPPER.createObjectNode();
    body.put("model", MODEL);
    var messages = body.putArray("messages");
    messages.addObject()
            .put("role", "system")
            .put("content", systemPrompt);
    messages.addObject()
            .put("role", "user")
            .put("content", userMessage);

    return post(body.toString()).at("/choices/0/message/content").asText();
}

JsonNode post(String body) throws Exception {
    var request = HttpRequest.newBuilder(URI.create(ENDPOINT))
            .header("Content-Type", "application/json")
            .header("Authorization", "Bearer " + TOKEN)
            .POST(HttpRequest.BodyPublishers.ofString(body))
            .build();
    return MAPPER.readTree(CLIENT.send(request, HttpResponse.BodyHandlers.ofString()).body());
}
```
|}

 - lignes 44 et 45 : le sujet et le nombre de personnes, extraits à la main de la question
 - lignes 49 à 51 : la lecture des deux fichiers Markdown
 - lignes 56 à 76 : les prompts système des trois agents, avec leurs données
 - ligne 85 : le premier agent reçoit le sujet du talk
 - ligne 91 : le passage de relais : on découpe la ligne renvoyée par le premier agent pour en extraire la salle
 - ligne 92 : le deuxième agent reçoit une question construite avec cette salle
 - lignes 99 à 105 : le message du troisième agent, construit avec les deux réponses précédentes
 - ligne 107 : le troisième agent
 - lignes 116 à 121 : l'appel d'un agent : la bannière, ce qu'il reçoit, et sa réponse
 - lignes 125 à 137 : la requête envoyée au modèle, avec une liste de messages créée à chaque appel : chaque agent repart d'une conversation vide

{|
```text
===== ❓ QUESTION ❓ =====
We expect 300 people for the talk about quantum compilers.
Is its room big enough, and if not, what do you suggest?

===== 🧩 AGENT sessionFinder 🧩 =====
→ quantum compilers
← Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20

===== 🧩 AGENT roomAnalyst 🧩 =====
→ What is the capacity of the Nautilus room?
← The Nautilus room has a capacity of 180 seats.

===== 🧩 AGENT advisor 🧩 =====
→ Session: Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20
Room: The Nautilus room has a capacity of 180 seats.
Expected attendance: 300 people

Is the room big enough? If not, what do you suggest?

===== 🤖 ANSWER 🤖 =====
No—the Nautilus room (capacity 180) cannot accommodate the expected 300 attendees. You’ll need to relocate the session to a larger venue (or use a combination of rooms with a shared livestream) or split the talk into multiple time slots to fit all participants.
```
|}

Pour voir le source complet de cet exemple, c'est [ici](https://github.com/philippart-s/java-ai-area-blog/blob/main/01_pure_java/_01_08_AgentWorkflow.java) 📜.

#### 📽️ Voyons ça en action !
<video controls class="video-centered">
  <source src="java-agent-workflow.mov" type="video/quicktime">
</video>

## 🛠️ Avec le SDK OpenAI

Le SDK OpenAI n'a pas de notion d'agent utilisable avec AI Endpoints.
Il contient bien des classes `beta/agents`, mais elles appellent les API `/v1/agents` et `/v1/responses`, propres à OpenAI, qu'AI Endpoints ne propose pas.
On enchaîne donc les appels nous-mêmes, comme en Java pur, le SDK se chargeant de construire les requêtes.

{|
```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 26+
//DEPS com.openai:openai-java:4.94.0
//
// Agent workflow example calling OVHcloud AI Endpoints (gpt-oss-120b)
// through the official OpenAI Java SDK (https://github.com/openai/openai-java).
//
// Three specialised agents answer one question, one after the other. An agent is
// nothing more than a system prompt of its own and a separate call to the model:
// sessionFinder reads the programme, roomAnalyst reads the room list, advisor
// concludes. The chaining is written here, in the program: each agent receives
// exactly what the code decides to hand it, and the model never chooses what
// happens next.
//
// The two markdown files are small enough to be pasted whole into the prompts,
// so there is no retrieval and no tool call anywhere in this program.
//
// Docs: https://www.ovhcloud.com/en/public-cloud/ai-endpoints/catalog/gpt-oss-120b/
// Docs: https://www.anthropic.com/engineering/building-effective-agents

import com.openai.client.OpenAIClient;
import com.openai.client.okhttp.OpenAIOkHttpClient;
import com.openai.models.chat.completions.ChatCompletionCreateParams;

// baseUrl must include the /v1 suffix. The token is read from
// OVH_AI_ENDPOINTS_ACCESS_TOKEN, exported by run.sh from .env.
final OpenAIClient CLIENT = OpenAIOkHttpClient.builder()
        .baseUrl("https://oai.endpoints.kepler.ai.cloud.ovh.net/v1")
        .apiKey(System.getenv("OVH_AI_ENDPOINTS_ACCESS_TOKEN"))
        //.logLevel(LogLevel.DEBUG)
        .build();

final String MODEL = "gpt-oss-120b";

void main() throws Exception {
    var question = """
            We expect 300 people for the talk about quantum compilers.
            Is its room big enough, and if not, what do you suggest?""";

    // What the code extracts from the question to feed the first agent. Pulling
    // these out by hand is the point: in this program nothing is decided at runtime.
    var topic = "quantum compilers";
    var expected = 300;

    // The knowledge of the agents, read from disk and pasted into their system
    // prompt. Relative to the current directory: run.sh cd's into this directory.
    var documentsDir = Path.of("..", "documents", "agents");
    var sessions = Files.readString(documentsDir.resolve("sessions.md"));
    var rooms = Files.readString(documentsDir.resolve("rooms.md"));

    // One system prompt per agent: the role, the format expected, and the data. The
    // ban on outside knowledge matters — the conference is fictional and the model
    // will happily invent a plausible programme if it is not told to abstain.
    var sessionFinder = """
            You are the session finder of a conference programme.
            Use only the programme below, never your own knowledge.
            Answer with a single line and nothing else: title | speaker | room | slot

            PROGRAMME:
            %s""".formatted(sessions);

    var roomAnalyst = """
            You are the room analyst of a conference venue.
            Use only the room list below, never your own knowledge.
            Answer in one short sentence of plain text, and always give the figures.

            ROOMS:
            %s""".formatted(rooms);

    var advisor = """
            You are advising the organiser of a conference.
            Use only the facts given in the message, never your own knowledge.
            Answer in two or three sentences. If a fact you would need is not in the
            message, say that it is missing rather than guessing it.""";

    IO.println("===== ❓ QUESTION ❓ =====");
    IO.println(question);
    IO.println();

    // 1) First agent: the topic in, one line out. The pipe-separated format is what
    //    makes the next step possible — the program has to read the answer, not
    //    just display it.
    var session = agent("sessionFinder", sessionFinder, topic);
    IO.println("← " + session);
    IO.println();

    // 2) The handoff. The room name is cut out of the first answer and becomes the
    //    question of the second agent, which knows nothing about the first one.
    var room = session.split("\\|")[2].trim();
    var roomFacts = agent("roomAnalyst", roomAnalyst, "What is the capacity of the " + room + " room?");
    IO.println("← " + roomFacts);
    IO.println();

    // 3) Last agent: it sees the two answers and the expected attendance, and
    //    nothing else. Nobody asked for the list of the other rooms, so it cannot
    //    suggest one.
    var brief = """
            Session: %s
            Room: %s
            Expected attendance: %d people

            Is the room big enough? If not, what do you suggest?"""
            .formatted(session, roomFacts, expected);

    var answer = agent("advisor", advisor, brief);
    IO.println();

    IO.println("===== 🤖 ANSWER 🤖 =====");
    IO.println(answer);
}

// Calls one agent: prints the banner and what it receives, returns its answer so
// that the caller can pass it on to the next agent.
String agent(String name, String systemPrompt, String userMessage) {
    IO.println("===== 🧩 AGENT " + name + " 🧩 =====");
    IO.println("→ " + userMessage);

    return ask(systemPrompt, userMessage);
}

// One set of parameters per agent. Nothing is kept between two calls: each agent
// starts from an empty conversation, with its own system message.
String ask(String systemPrompt, String userMessage) {
    var params = ChatCompletionCreateParams.builder()
            .model(MODEL)
            .addSystemMessage(systemPrompt)
            .addUserMessage(userMessage)
            .build();

    return CLIENT.chat().completions().create(params)
            .choices().getFirst()
            .message().content().orElse("");
}
```
|}

 - lignes 27 à 31 : le client OpenAI, pointé sur AI Endpoints
 - ligne 83 : le premier agent reçoit le sujet du talk
 - ligne 89 : le passage de relais, en découpant la ligne renvoyée par le premier agent
 - ligne 90 : le deuxième agent
 - lignes 97 à 103 : le message du troisième agent
 - ligne 105 : le troisième agent
 - lignes 123 à 133 : un jeu de paramètres par appel, avec le message système de l'agent et le message utilisateur. Là encore, rien n'est conservé d'un agent à l'autre

{|
```text
===== ❓ QUESTION ❓ =====
We expect 300 people for the talk about quantum compilers.
Is its room big enough, and if not, what do you suggest?

===== 🧩 AGENT sessionFinder 🧩 =====
→ quantum compilers
← Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20

===== 🧩 AGENT roomAnalyst 🧩 =====
→ What is the capacity of the Nautilus room?
← The Nautilus room has a capacity of 180 seats.

===== 🧩 AGENT advisor 🧩 =====
→ Session: Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20
Room: The Nautilus room has a capacity of 180 seats.
Expected attendance: 300 people

Is the room big enough? If not, what do you suggest?

===== 🤖 ANSWER 🤖 =====
No, the Nautilus room’s 180‑seat capacity is insufficient for the expected 300 attendees. You could move the session to a larger venue, split the talk into two parallel slots, or keep the room and provide a live‑stream/overflow area for the additional participants.
```
|}

Pour voir le source complet de cet exemple, c'est [ici](https://github.com/philippart-s/java-ai-area-blog/blob/main/02_sdk_java/_02_08_AgentWorkflow.java) 📜.

#### 📽️ Voyons ça en action !
<video controls class="video-centered">
  <source src="java-sdk-agent-workflow.mov" type="video/quicktime">
</video>

## 🦜 Avec LangChain4j

Avec LangChain4j, on change de dimension : la librairie propose un module dédié, [langchain4j-agentic](https://docs.langchain4j.dev/tutorials/agents).
Un agent y est déclaré comme un AI Service : une interface, dont la méthode est annotée avec `@Agent`.
Chaque agent écrit sa réponse dans un espace partagé, l'_agentic scope_, sous un nom (`outputKey`) que les agents suivants peuvent lire.

{|
```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 26+
//DEPS dev.langchain4j:langchain4j:1.22.0
//DEPS dev.langchain4j:langchain4j-open-ai:1.22.0
//DEPS dev.langchain4j:langchain4j-agentic:1.22.0-beta32
//DEPS org.slf4j:slf4j-nop:2.0.20
//
// Agent workflow example calling OVHcloud AI Endpoints (gpt-oss-120b)
// through LangChain4j agentic (https://github.com/langchain4j/langchain4j).
//
// Three specialised agents answer one question, one after the other. Each one is
// an interface whose method carries @Agent, with its own system prompt and its
// own output key. sequenceBuilder() runs them in the order they are listed, and
// the order is the only thing the code decides: the model never chooses what
// happens next.
//
// The agentic module is still in beta and its version is not the one of the core
// library.
//
// Docs: https://www.ovhcloud.com/en/public-cloud/ai-endpoints/catalog/gpt-oss-120b/
// Docs: https://docs.langchain4j.dev/tutorials/agents

import dev.langchain4j.agentic.Agent;
import dev.langchain4j.agentic.AgenticServices;
import dev.langchain4j.agentic.UntypedAgent;
import dev.langchain4j.agentic.observability.AgentListener;
import dev.langchain4j.agentic.observability.AgentRequest;
import dev.langchain4j.agentic.observability.AgentResponse;
import dev.langchain4j.model.chat.ChatModel;
import dev.langchain4j.model.openai.OpenAiChatModel;
import dev.langchain4j.service.UserMessage;
import dev.langchain4j.service.V;

import java.time.Duration;

// The three agents. outputKey names the value the agent writes in the shared
// scope, and {{...}} reads a value another agent has already written: that is the
// whole handoff, no string is parsed by hand.
//
// The interfaces are public because the framework invokes their methods by
// reflection: package-private ones are rejected with an IllegalAccessException.
public interface SessionFinder {
    @UserMessage("{{topic}}")
    @Agent(name = "sessionFinder", description = "Finds the session covering a topic", outputKey = "session")
    String findSession(@V("topic") String topic);
}

public interface RoomAnalyst {
    @UserMessage("""
            A session is described by this line: {{session}}
            What is the capacity of the room it takes place in?""")
    @Agent(name = "roomAnalyst", description = "Answers questions about the rooms", outputKey = "roomFacts")
    String analyse(@V("session") String session);
}

public interface Advisor {
    @UserMessage("""
            Session: {{session}}
            Room: {{roomFacts}}
            Expected attendance: {{expected}} people

            Is the room big enough? If not, what do you suggest?""")
    @Agent(name = "advisor", description = "Recommends what to do with a session", outputKey = "recommendation")
    String advise(@V("session") String session, @V("roomFacts") String roomFacts, @V("expected") int expected);
}

void main() throws Exception {
    // baseUrl must include the /v1 suffix. The token is read from
    // OVH_AI_ENDPOINTS_ACCESS_TOKEN, exported by run.sh from .env.
    final String baseUrl = "https://oai.endpoints.kepler.ai.cloud.ovh.net/v1";
    final String model = "gpt-oss-120b";
    final String token = System.getenv("OVH_AI_ENDPOINTS_ACCESS_TOKEN");

    var question = """
            We expect 300 people for the talk about quantum compilers.
            Is its room big enough, and if not, what do you suggest?""";

    // What the code extracts from the question to feed the workflow. Pulling these
    // out by hand is the point: in this program nothing is decided at runtime.
    var topic = "quantum compilers";
    var expected = 300;

    // The knowledge of the agents, read from disk and pasted into their system
    // prompt. Relative to the current directory: run.sh cd's into this directory.
    var documentsDir = Path.of("..", "documents", "agents");
    var sessions = Files.readString(documentsDir.resolve("sessions.md"));
    var rooms = Files.readString(documentsDir.resolve("rooms.md"));

    // Three sequential calls, well past the one-minute default of LangChain4j.
    ChatModel chatModel = OpenAiChatModel.builder()
            .baseUrl(baseUrl)
            .apiKey(token)
            .modelName(model)
            .timeout(Duration.ofMinutes(3))
            // .logRequests(true)
            // .logResponses(true)
            .build();

    // The listener prints what an agent receives and returns. The framework knows
    // their names, so nothing has to be passed around to display them. It is set on
    // the three agents and not on the sequence, which would announce itself too.
    AgentListener listener = new AgentListener() {
        @Override
        public void beforeAgentInvocation(AgentRequest request) {
            IO.println("===== 🧩 AGENT " + request.agentName() + " 🧩 =====");
            request.inputs().forEach((key, value) -> IO.println("→ " + key + " = " + value));
        }

        @Override
        public void afterAgentInvocation(AgentResponse response) {
            IO.println("← " + response.output());
            IO.println();
        }
    };

    // One system prompt per agent: the role, the format expected, and the data. The
    // ban on outside knowledge matters — the conference is fictional and the model
    // will happily invent a plausible programme if it is not told to abstain.
    var sessionFinder = AgenticServices.agentBuilder(SessionFinder.class)
            .chatModel(chatModel)
            .listener(listener)
            .systemMessage("""
                    You are the session finder of a conference programme.
                    Use only the programme below, never your own knowledge.
                    Answer with a single line and nothing else: title | speaker | room | slot

                    PROGRAMME:
                    %s""".formatted(sessions))
            .build();

    var roomAnalyst = AgenticServices.agentBuilder(RoomAnalyst.class)
            .chatModel(chatModel)
            .listener(listener)
            .systemMessage("""
                    You are the room analyst of a conference venue.
                    Use only the room list below, never your own knowledge.
                    Answer in one short sentence of plain text, and always give the figures.

                    ROOMS:
                    %s""".formatted(rooms))
            .build();

    var advisor = AgenticServices.agentBuilder(Advisor.class)
            .chatModel(chatModel)
            .listener(listener)
            .systemMessage("""
                    You are advising the organiser of a conference.
                    Use only the facts given in the message, never your own knowledge.
                    Answer in two or three sentences. If a fact you would need is not in the
                    message, say that it is missing rather than guessing it.""")
            .build();

    // The sequence: the three agents in the order they run, and the key holding the
    // value to return. Nobody asked for the list of the other rooms, so the advisor
    // cannot suggest one.
    UntypedAgent workflow = AgenticServices.sequenceBuilder()
            .subAgents(sessionFinder, roomAnalyst, advisor)
            .outputKey("recommendation")
            .build();

    IO.println("===== ❓ QUESTION ❓ =====");
    IO.println(question);
    IO.println();

    // The agent banners are printed during this call, hence the answer kept aside.
    var answer = workflow.invoke(Map.of("topic", topic, "expected", expected));

    IO.println("===== 🤖 ANSWER 🤖 =====");
    IO.println(answer);
}
```
|}

 - lignes 40 et 41 : les interfaces doivent être publiques, car le framework appelle leurs méthodes par réflexion. Une interface _package-private_ provoque une `IllegalAccessException` à l'exécution
 - lignes 42 à 46 : le premier agent. Son message utilisateur est le sujet (`\{\{topic\}\}`), et il écrit sa réponse dans l'espace partagé sous le nom `session`
 - lignes 48 à 54 : le deuxième agent lit `\{\{session\}\}`, la réponse du premier, et écrit la sienne sous le nom `roomFacts`
 - lignes 56 à 65 : le troisième agent lit les deux réponses précédentes et le nombre de personnes attendues
 - ligne 94 : trois appels successifs au modèle dépassent largement la minute de timeout par défaut de LangChain4j
 - lignes 102 à 114 : un _listener_ qui affiche ce que reçoit et renvoie chaque agent.
 - lignes 119 à 151 : la création des trois agents, chacun avec son prompt système et ses données. 
 - lignes 156 à 159 : la séquence : les trois agents dans leur ordre d'exécution, et le nom de la valeur à renvoyer
 - ligne 166 : l'exécution du workflow, avec les deux valeurs initiales de l'espace partagé

Le passage de relais a changé : plus besoin de découper la réponse du premier agent, le deuxième la reçoit en entier et c'est au modèle d'y trouver la salle.

{|
```text
===== ❓ QUESTION ❓ =====
We expect 300 people for the talk about quantum compilers.
Is its room big enough, and if not, what do you suggest?

===== 🧩 AGENT sessionFinder 🧩 =====
→ topic = quantum compilers
← Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20

===== 🧩 AGENT roomAnalyst 🧩 =====
→ session = Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20
← The session is in the Nautilus room, which has a capacity of 180 seats.

===== 🧩 AGENT advisor 🧩 =====
→ session = Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20
→ expected = 300
→ roomFacts = The session is in the Nautilus room, which has a capacity of 180 seats.
← No, the Nautilus room (180 seats) is too small for the expected 300 attendees. I recommend moving the session to a larger venue that can accommodate at least 300 people (e.g., a hall with ≥ 300 seats), or alternatively splitting the session into two back‑to‑back slots or limiting registration to the room’s capacity and using a live‑stream to include the overflow.

===== 🤖 ANSWER 🤖 =====
No, the Nautilus room (180 seats) is too small for the expected 300 attendees. I recommend moving the session to a larger venue that can accommodate at least 300 people (e.g., a hall with ≥ 300 seats), or alternatively splitting the session into two back‑to‑back slots or limiting registration to the room’s capacity and using a live‑stream to include the overflow.
```
|}

Les entrées de chaque agent sont maintenant nommées, elles viennent directement de l'espace partagé.

Pour voir le source complet de cet exemple, c'est [ici](https://github.com/philippart-s/java-ai-area-blog/blob/main/03_langchain4j/_03_09_AgentWorkflow.java) 📜.

#### 📽️ Voyons ça en action !
<video controls class="video-centered">
  <source src="langchain4j-agent-workflow.mov" type="video/quicktime">
</video>

## ⚡️ Avec Quarkus

Quarkus s'appuie sur le module agentique de LangChain4j avec l'extension `quarkus-langchain4j-agentic`, et fidèle à ses habitudes, remplace les _builders_ par des annotations.
Rien à ajouter dans le fichier `application.properties`, celui des exemples précédents suffit.

{|
```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 26+
// jboss-threads needs java.lang opened on Java 24+ (thread-local reset capability).
//JAVA_OPTIONS --add-opens=java.base/java.lang=ALL-UNNAMED
//DEPS io.quarkus.platform:quarkus-bom:3.33.4.1@pom
//DEPS io.quarkiverse.langchain4j:quarkus-langchain4j-openai:1.14.2
//DEPS io.quarkiverse.langchain4j:quarkus-langchain4j-agentic:1.14.2
//
// Agent workflow example calling OVHcloud AI Endpoints (gpt-oss-120b)
// through Quarkus + quarkus-langchain4j
// (https://github.com/quarkiverse/quarkus-langchain4j).
//
// Single-file Quarkus application run by JBang. Three specialised agents answer
// one question, one after the other. Each one is an interface method annotated
// with @Agent, with its own system prompt and its own output key, and
// @SequenceAgent lists them in the order they run. That order is the only thing
// the code decides: the model never chooses what happens next.
//
// The two markdown files are small enough to be pasted whole into the prompts,
// so there is no retrieval and no tool call anywhere in this program.
//
// Docs: https://www.ovhcloud.com/en/public-cloud/ai-endpoints/catalog/gpt-oss-120b/
// Docs: https://docs.quarkiverse.io/quarkus-langchain4j/dev/agentic.html

//FILES application.properties

import dev.langchain4j.agentic.Agent;
import dev.langchain4j.agentic.declarative.SequenceAgent;
import dev.langchain4j.agentic.observability.AgentListener;
import dev.langchain4j.agentic.observability.AgentRequest;
import dev.langchain4j.agentic.observability.AgentResponse;
import dev.langchain4j.service.SystemMessage;
import dev.langchain4j.service.UserMessage;
import dev.langchain4j.service.V;
import io.quarkus.runtime.QuarkusApplication;
import io.quarkus.runtime.annotations.QuarkusMain;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.context.control.ActivateRequestContext;
import jakarta.inject.Inject;

import java.nio.file.Files;
import java.nio.file.Path;

@QuarkusMain
public class _04_08_AgentWorkflow implements QuarkusApplication {

    // The agents are nested, and public, because the framework invokes their
    // methods by reflection: a package-private interface is rejected with an
    // IllegalAccessException, and a file may hold only one public top-level type.

    // The three agents. outputKey names the value the agent writes in the shared
    // scope, and {...} reads a value already in it — what the caller passed in, or
    // what an earlier agent wrote: that is the whole handoff, no string is parsed
    // by hand.
    //
    // The ban on outside knowledge matters — the conference is fictional and the
    // model will happily invent a plausible programme if it is not told to abstain.
    public interface SessionFinder {
        @SystemMessage("""
                You are the session finder of a conference programme.
                Use only the programme below, never your own knowledge.
                Answer with a single line and nothing else: title | speaker | room | slot

                PROGRAMME:
                {sessions}""")
        @UserMessage("{topic}")
        @Agent(name = "sessionFinder", description = "Finds the session covering a topic", outputKey = "session")
        String findSession(@V("topic") String topic, @V("sessions") String sessions);
    }

    public interface RoomAnalyst {
        @SystemMessage("""
                You are the room analyst of a conference venue.
                Use only the room list below, never your own knowledge.
                Answer in one short sentence of plain text, and always give the figures.

                ROOMS:
                {rooms}""")
        @UserMessage("""
                A session is described by this line: {session}
                What is the capacity of the room it takes place in?""")
        @Agent(name = "roomAnalyst", description = "Answers questions about the rooms", outputKey = "roomFacts")
        String analyse(@V("session") String session, @V("rooms") String rooms);
    }

    public interface Advisor {
        @SystemMessage("""
                You are advising the organiser of a conference.
                Use only the facts given in the message, never your own knowledge.
                Answer in two or three sentences. If a fact you would need is not in the
                message, say that it is missing rather than guessing it.""")
        @UserMessage("""
                Session: {session}
                Room: {roomFacts}
                Expected attendance: {expected} people

                Is the room big enough? If not, what do you suggest?""")
        @Agent(name = "advisor", description = "Recommends what to do with a session", outputKey = "recommendation")
        String advise(@V("session") String session, @V("roomFacts") String roomFacts, @V("expected") int expected);
    }

    // The sequence: the three agents in the order they run, and the key holding the
    // value to return. Nobody asked for the list of the other rooms, so the advisor
    // cannot suggest one.
    public interface ConferencePlanner {
        @SequenceAgent(name = "conferencePlanner", outputKey = "recommendation",
                subAgents = {SessionFinder.class, RoomAnalyst.class, Advisor.class})
        String plan(@V("topic") String topic, @V("expected") int expected,
                @V("sessions") String sessions, @V("rooms") String rooms);
    }

    // Any AgentListener bean is picked up by the extension: the framework knows the
    // names of the agents, so nothing has to be passed around to display them. The
    // sequence is an agent too and would announce itself, hence the name skipped.
    @ApplicationScoped
    public static class WorkflowListener implements AgentListener {

        @Override
        public void beforeAgentInvocation(AgentRequest request) {
            if ("conferencePlanner".equals(request.agentName())) {
                return;
            }

            IO.println("===== 🧩 AGENT " + request.agentName() + " 🧩 =====");

            // The two markdown files travel in the scope like any other value, and
            // printing them would bury what the agents actually exchange.
            request.inputs().forEach((key, value) -> {
                if (!"sessions".equals(key) && !"rooms".equals(key)) {
                    IO.println("→ " + key + " = " + value);
                }
            });
        }

        @Override
        public void afterAgentInvocation(AgentResponse response) {
            if ("conferencePlanner".equals(response.agentName())) {
                return;
            }

            IO.println("← " + response.output());
            IO.println();
        }
    }

    @Inject
    ConferencePlanner planner;

    // @ActivateRequestContext makes the CDI request scope available for the call.
    @Override
    @ActivateRequestContext
    public int run(String... args) throws Exception {
        var question = """
                We expect 300 people for the talk about quantum compilers.
                Is its room big enough, and if not, what do you suggest?""";

        // What the code extracts from the question to feed the workflow. Pulling
        // these out by hand is the point: nothing is decided at runtime.
        var topic = "quantum compilers";
        var expected = 300;

        // The knowledge of the agents, read from disk and pasted into their system
        // prompt. Relative to the current directory: run.sh cd's into this directory.
        var documentsDir = Path.of("..", "documents", "agents");
        var sessions = Files.readString(documentsDir.resolve("sessions.md"));
        var rooms = Files.readString(documentsDir.resolve("rooms.md"));

        IO.println("===== ❓ QUESTION ❓ =====");
        IO.println(question);
        IO.println();

        // The agent banners are printed during this call, hence the answer kept aside.
        var answer = planner.plan(topic, expected, sessions, rooms);

        IO.println("===== 🤖 ANSWER 🤖 =====");
        IO.println(answer);
        return 0;
    }
}
```
|}

 - ligne 7 : l'extension `quarkus-langchain4j-agentic`
 - lignes 58 à 69 : le premier agent, avec son prompt système dans `@SystemMessage`. Les templates de Quarkus utilisent Qute, avec des accolades simples (`\{topic\}`)
 - lignes 64, 65 et 68 : le programme est injecté dans le prompt avec `\{sessions\}`, une valeur de l'espace partagé comme une autre, déclarée en paramètre de l'agent avec `@V("sessions")`
 - lignes 71 à 100 : le deuxième et le troisième agents, qui lisent les réponses précédentes dans l'espace partagé
 - lignes 105 à 110 : la séquence, déclarée avec `@SequenceAgent` et la liste des agents dans leur ordre d'exécution. Ses paramètres (lignes 108 et 109) sont les valeurs de départ de l'espace partagé : le sujet, le nombre de personnes attendues et le contenu des deux fichiers
 - lignes 115 à 144 : le listener, un simple bean CDI que l'extension détecte toute seule. 
 - lignes 146 et 147 : l'injection de la séquence, comme n'importe quel AI Service
 - lignes 164 à 166 : la lecture des deux fichiers Markdown
 - ligne 173 : l'exécution du workflow

{|
```text
===== ❓ QUESTION ❓ =====
We expect 300 people for the talk about quantum compilers.
Is its room big enough, and if not, what do you suggest?

===== 🧩 AGENT sessionFinder 🧩 =====
→ topic = quantum compilers
← Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20

===== 🧩 AGENT roomAnalyst 🧩 =====
→ session = Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20
← The Nautilus room has a capacity of 180 seats.

===== 🧩 AGENT advisor 🧩 =====
→ session = Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20
→ expected = 300
→ roomFacts = The Nautilus room has a capacity of 180 seats.
← No, the Nautilus room’s capacity of 180 seats is insufficient for the expected 300 attendees. I recommend relocating the session to a larger venue or splitting it into multiple parallel sessions (or a hybrid format with a livestream and overflow space) to accommodate everyone.

===== 🤖 ANSWER 🤖 =====
No, the Nautilus room’s capacity of 180 seats is insufficient for the expected 300 attendees. I recommend relocating the session to a larger venue or splitting it into multiple parallel sessions (or a hybrid format with a livestream and overflow space) to accommodate everyone.
```
|}

Pour voir le source complet de cet exemple, c'est [ici](https://github.com/philippart-s/java-ai-area-blog/blob/main/04_quarkus/_04_08_AgentWorkflow.java) 📜.

#### 📽️ Voyons ça en action !
<video controls class="video-centered">
  <source src="quarkus-agent-workflow.mov" type="video/quicktime">
</video>

## ☘️ Avec Spring AI

Spring AI n'a pas (encore) de module dédié aux agents, pour l'instant seule une documentation décrit comment le faire de manière programatique :  [Building Effective Agents](https://docs.spring.io/spring-ai/reference/api/effective-agents.html).
On se retrouve donc avec un code très proche de la version Java pur.

> ⚠️ Il existe un projet en incubation, [spring-ai-agent](https://github.com/spring-projects-experimental/spring-ai-agent), qui est prévu avec la release de Spring AI 3.0 en mai 2027.

{|
```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 26+
//DEPS org.springframework.boot:spring-boot-dependencies:4.1.2@pom
//DEPS org.springframework.ai:spring-ai-bom:2.0.2@pom
//DEPS org.springframework.boot:spring-boot-starter:4.1.2
// AspectJ weaver, required by Spring AI's ChatClient advisors (AOP).
//DEPS org.aspectj:aspectjweaver:1.9.26
//DEPS org.springframework.ai:spring-ai-starter-model-openai:2.0.2
// Servlet API present only so Boot's web-servlet config classes resolve during
// bean introspection; the app stays non-web (spring.main.web-application-type=none).
//DEPS jakarta.servlet:jakarta.servlet-api:6.1.0
//
// Agent workflow example calling OVHcloud AI Endpoints (gpt-oss-120b)
// through Spring AI (https://docs.spring.io/spring-ai/reference/).
//
// Single-file Spring Boot application run by JBang. Three specialised agents
// answer one question, one after the other. An agent is nothing more than a
// system prompt of its own and a separate call to the ChatClient: there is no
// agent type in Spring AI, and its own documentation writes this chain with the
// ordinary client. The chaining is written here, in the program: each agent
// receives exactly what the code decides to hand it.
//
// The two markdown files are small enough to be pasted whole into the prompts,
// so there is no retrieval and no tool call anywhere in this program.
//
// Docs: https://www.ovhcloud.com/en/public-cloud/ai-endpoints/catalog/gpt-oss-120b/
// Docs: https://docs.spring.io/spring-ai/reference/api/effective-agents.html

//FILES application.properties

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.SpringBootConfiguration;
import org.springframework.boot.autoconfigure.EnableAutoConfiguration;
import org.springframework.context.annotation.Bean;

import java.nio.file.Files;
import java.nio.file.Path;

// NOT @SpringBootApplication: this file lives in the default package, so its
// @ComponentScan would scan the whole classpath and break Spring's own config.
@SpringBootConfiguration
@EnableAutoConfiguration
public class _05_08_AgentWorkflow {

    public static void main(String[] args) {
        SpringApplication.run(_05_08_AgentWorkflow.class, args);
    }

    @Bean
    CommandLineRunner run(ChatClient.Builder builder) {
        return args -> {
            var question = """
                    We expect 300 people for the talk about quantum compilers.
                    Is its room big enough, and if not, what do you suggest?""";

            // What the code extracts from the question to feed the first agent.
            // Pulling these out by hand is the point: nothing is decided at runtime.
            var topic = "quantum compilers";
            var expected = 300;

            // The knowledge of the agents, read from disk and pasted into their system
            // prompt. Relative to the current directory: run.sh cd's into this directory.
            var documentsDir = Path.of("..", "documents", "agents");
            var sessions = Files.readString(documentsDir.resolve("sessions.md"));
            var rooms = Files.readString(documentsDir.resolve("rooms.md"));

            // One system prompt per agent: the role, the format expected, and the data.
            // The ban on outside knowledge matters — the conference is fictional and the
            // model will happily invent a plausible programme if it is not told to abstain.
            var sessionFinder = """
                    You are the session finder of a conference programme.
                    Use only the programme below, never your own knowledge.
                    Answer with a single line and nothing else: title | speaker | room | slot

                    PROGRAMME:
                    %s""".formatted(sessions);

            var roomAnalyst = """
                    You are the room analyst of a conference venue.
                    Use only the room list below, never your own knowledge.
                    Answer in one short sentence of plain text, and always give the figures.

                    ROOMS:
                    %s""".formatted(rooms);

            var advisor = """
                    You are advising the organiser of a conference.
                    Use only the facts given in the message, never your own knowledge.
                    Answer in two or three sentences. If a fact you would need is not in the
                    message, say that it is missing rather than guessing it.""";

            // A single client serves the three agents: what tells them apart is the
            // system prompt passed on each call, not the object calling the model.
            var chatClient = builder.build();

            IO.println("===== ❓ QUESTION ❓ =====");
            IO.println(question);
            IO.println();

            // 1) First agent: the topic in, one line out. The pipe-separated format is
            //    what makes the next step possible — the program has to read the answer,
            //    not just display it.
            var session = agent(chatClient, "sessionFinder", sessionFinder, topic);
            IO.println("← " + session);
            IO.println();

            // 2) The handoff. The room name is cut out of the first answer and becomes
            //    the question of the second agent, which knows nothing about the first.
            var room = session.split("\\|")[2].trim();
            var roomFacts = agent(chatClient, "roomAnalyst", roomAnalyst,
                    "What is the capacity of the " + room + " room?");
            IO.println("← " + roomFacts);
            IO.println();

            // 3) Last agent: it sees the two answers and the expected attendance, and
            //    nothing else. Nobody asked for the list of the other rooms, so it
            //    cannot suggest one.
            var brief = """
                    Session: %s
                    Room: %s
                    Expected attendance: %d people

                    Is the room big enough? If not, what do you suggest?"""
                    .formatted(session, roomFacts, expected);

            var answer = agent(chatClient, "advisor", advisor, brief);
            IO.println();

            IO.println("===== 🤖 ANSWER 🤖 =====");
            IO.println(answer);
        };
    }

    // Calls one agent: prints the banner and what it receives, returns its answer so
    // that the caller can pass it on to the next agent. Nothing is kept between two
    // calls: each agent starts from an empty conversation.
    static String agent(ChatClient chatClient, String name, String systemPrompt, String userMessage) {
        IO.println("===== 🧩 AGENT " + name + " 🧩 =====");
        IO.println("→ " + userMessage);

        return chatClient.prompt()
                .system(systemPrompt)
                .user(userMessage)
                .call()
                .content();
    }
}
```
|}

 - lignes 72 à 92 : les prompts système des trois agents, avec leurs données
 - ligne 96 : un seul `ChatClient` pour les trois agents : ce qui les distingue, c'est le prompt système passé à chaque appel
 - ligne 105 : le premier agent reçoit le sujet du talk
 - ligne 111 : le passage de relais, en découpant la ligne renvoyée par le premier agent
 - lignes 112 et 113 : le deuxième agent
 - lignes 120 à 126 : le message du troisième agent
 - ligne 128 : le troisième agent
 - lignes 139 à 148 : l'appel d'un agent, avec `.system()` et `.user()` sur une conversation vide

{|
```text
===== ❓ QUESTION ❓ =====
We expect 300 people for the talk about quantum compilers.
Is its room big enough, and if not, what do you suggest?

===== 🧩 AGENT sessionFinder 🧩 =====
→ quantum compilers
← Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20

===== 🧩 AGENT roomAnalyst 🧩 =====
→ What is the capacity of the Nautilus room?
← The Nautilus room has a capacity of 180 seats.

===== 🧩 AGENT advisor 🧩 =====
→ Session: Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20
Room: The Nautilus room has a capacity of 180 seats.
Expected attendance: 300 people

Is the room big enough? If not, what do you suggest?

===== 🤖 ANSWER 🤖 =====
No – the Nautilus room can hold only 180 people, which is well short of the 300 attendees you expect. I recommend moving the session to a larger venue, splitting it into two back‑to‑back slots, or keeping the room but adding an overflow area with a live‑stream feed so the extra participants can still follow the talk.
```
|}

Pour voir le source complet de cet exemple, c'est [ici](https://github.com/philippart-s/java-ai-area-blog/blob/main/05_spring/_05_08_AgentWorkflow.java) 📜.

#### 📽️ Voyons ça en action !
<video controls class="video-centered">
  <source src="spring-agent-workflow.mov" type="video/quicktime">
</video>

# 🙈 L'angle mort du workflow

Si vous avez lu les réponses attentivement, elles se ressemblent toutes : déplacer le talk dans une salle plus grande, le découper en deux créneaux, ou ajouter une salle de débordement avec une retransmission.
Aucune ne dit **quelle** salle 🤔.

Pourtant, avec les deux fichiers sous les yeux, la réponse est évidente : la salle Coral fait 420 places, et elle est libre le jeudi à 9h30.

Ce n'est pas le modèle qui se trompe, c'est notre workflow qui ne lui a pas donné l'information :
 - `roomAnalyst` connaît toutes les salles, mais on lui a seulement demandé la capacité de la salle Nautilus
 - `advisor` ne reçoit que les deux réponses précédentes, et n'a aucun moyen de demander autre chose

Le chemin est écrit dans le code, il est donc parfaitement **prévisible** : même enchaînement, mêmes appels, et la même réponse, aux formulations près, quelle que soit la stack 🎯.
Mais il est prévisible jusque dans ses angles morts : si la question n'a pas été prévue par la développeuse ou le développeur, aucun agent ne la posera.

> ℹ️ On pourrait bien sûr ajouter une étape qui demande à `roomAnalyst` la liste des salles assez grandes. Mais ce serait encore une fois au code de prévoir la question, et il faudrait recommencer à chaque nouveau cas.

# 🔭 Et après ?

La suite logique, c'est de laisser le modèle décider de l'enchaînement : un agent **superviseur** qui reçoit la question, choisit quel agent appeler, avec quelle demande, et recommence tant qu'il lui manque une information.
Ce sera le sujet de la deuxième partie consacrée aux agents 😉.
Et si, en plus, les agents ont des outils à leur disposition, le superviseur peut aller chercher lui-même l'information qui manquait, sans que le code l'ait prévue.

Le _prompt chaining_ n'est pas le seul workflow possible, l'article d'Anthropic en décrit d'autres : le routage vers un agent selon la question, l'exécution de plusieurs agents en parallèle, ou encore un agent qui évalue et fait corriger le travail d'un autre.
LangChain4j et Quarkus proposent d'ailleurs des équivalents à `sequenceBuilder()` / `@SequenceAgent` pour ces cas : agents en parallèle, conditionnels ou en boucle.

Vous retrouverez les détails sur les agents ici :
- [Building effective agents (Anthropic)](https://www.anthropic.com/engineering/building-effective-agents)
- [LangChain4j](https://docs.langchain4j.dev/tutorials/agents)
- [Quarkus LangChain4j](https://docs.quarkiverse.io/quarkus-langchain4j/dev/agentic.html)
- [Spring AI](https://docs.spring.io/spring-ai/reference/api/effective-agents.html)

# 🏁 Conclusion

Voilà pour cette première partie sur les agents.
Derrière le terme, on retrouve des appels au modèle que l'on connaît depuis la [partie 1](/blog/2026-07-21-java-and-ai-part1), chacun avec son prompt système, ses données et son format de réponse.
En enchaînant ces appels dans le code, on obtient un workflow simple, prévisible et facile à tester... mais qui ne fera jamais que ce qu'on a prévu pour lui.

L'ensemble du code source est disponible dans le dépôt GitHub [java-ai-area-blog](https://github.com/philippart-s/java-ai-area-blog).

Si vous êtes arrivés jusque-là, merci de m'avoir lu et s'il y a des coquilles n'hésitez pas à me faire une [issue ou PR](https://github.com/philippart-s/blog) 😊.
