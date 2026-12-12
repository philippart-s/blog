---
title: "☕️ Java à l'ère de l'IA 🤖 - partie 8 : agents (2/2)"
description: "Choice. The problem is choice. ©Neo"
link: /2026-12-11-java-and-ai-part8
image: cover.png
tags:
  - Java
  - IA
  - Code
  - Agents
author: wildagsx
---

🏴󠁧󠁢󠁥󠁮󠁧󠁿 You can find the English version of this article [here]({site.url}2026-12-11-java-and-ai-part8-en) 🏴󠁧󠁢󠁥󠁮󠁧󠁿.

## TL;DR
> 🧑‍✈️ Huitième article de la série sur l'IA dans vos applications Java ☕️, et second consacré aux **agents** : place au **superviseur**.  
> 🔀 Dans la [partie 7](/blog/2026-12-08-java-and-ai-part7), le code décidait de l'ordre des agents. Ici, c'est un appel au modèle de plus, le superviseur, qui choisit l'agent suivant et ce qu'on lui demande.  
> 🙈 Résultat : le superviseur peut revenir vers un agent avec une nouvelle question, et l'angle mort de la partie 7 disparaît.  
> ⚖️ Le prix à payer : des exécutions qui ne se ressemblent pas, plus d'appels au modèle, et une boucle qu'il faut borner.  
> ☕️ Le même use case est implémenté du plus bas niveau au plus haut : Bash, Java pur, le SDK OpenAI, LangChain4j, Quarkus et Spring AI.  
> 🐙 Tous les exemples utilisent [AI Endpoints](https://www.ovhcloud.com/en/public-cloud/ai-endpoints/) d'OVHcloud et sont disponibles [ici](https://github.com/philippart-s/java-ai-area-blog).

<br/>

# 📜 Introduction

Petit rappel des épisodes précédents : cet article fait partie d'une série d'articles visant à expliquer comment intégrer de l'IA dans les applications que nous développons en Java ☕️.
Après les bases ([partie 1](/blog/2026-07-21-java-and-ai-part1)), la mémoire ([partie 2](/blog/2026-08-03-java-and-ai-part2) et [partie 3](/blog/2026-08-27-java-and-ai-part3)), le RAG ([partie 4](/blog/2026-10-28-java-and-ai-part4)), le function calling ([partie 5](/blog/2026-11-16-java-and-ai-part5)), MCP ([partie 6](/blog/2026-12-02-java-and-ai-part6)) et un premier article sur les agents ([partie 7](/blog/2026-12-08-java-and-ai-part7)), voici la suite promise : le **superviseur** 🧑‍✈️.

Dans la [partie 7](/blog/2026-12-08-java-and-ai-part7), trois agents répondaient à la question d'une organisatrice ou d'un organisateur de conférence : _on attend 300 personnes pour le talk sur les compilateurs quantiques, sa salle est-elle assez grande, et sinon, que proposez-vous ?_
L'enchaînement était écrit dans le code : `sessionFinder` trouvait le talk et sa salle, `roomAnalyst` donnait la capacité de cette salle, et `advisor` concluait.
Ça marchait... jusqu'à un certain point : toutes les réponses proposaient « une salle plus grande » sans jamais dire laquelle, alors que la salle Coral (420 places) est libre au même moment 🙈.
Personne n'avait demandé à `roomAnalyst` la liste des autres salles, et `advisor` n'avait aucun moyen de la demander.

# 🤷 Mais pourquoi un superviseur ?

Pour combler cet angle mort avec un workflow, il faudrait ajouter une étape « demander les salles assez grandes et libres ».
Puis une autre pour le cas suivant, puis encore une autre... 😩
Le code devrait prévoir toutes les questions que les agents pourraient avoir besoin de se poser.

L'idée du superviseur est inverse : on ne code plus le chemin, on laisse le modèle le choisir.
C'est ce qu'Anthropic appelle un **agent** au sens strict dans [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) : le modèle décide lui-même de la suite, en fonction de ce qu'il a déjà obtenu.
J'avais présenté ce mode d'orchestration, avec un schéma, dans [L'IA et ses agents, comment ça marche ?](/blog/2026-01-22-ai-agents) : place maintenant au code, sur les six stacks de la série 🤓.

> ⚠️ Plus de liberté veut aussi dire moins de contrôle : deux exécutions ne se ressemblent pas forcément, chaque décision coûte un appel au modèle de plus, et rien n'empêche un modèle de ne jamais s'arrêter. On y reviendra à la fin de l'article.

# 🔎 Comment ça fonctionne ?

Les trois agents de la [partie 7](/blog/2026-12-08-java-and-ai-part7) ne changent pas : mêmes prompts système, mêmes données ([sessions.md](https://github.com/philippart-s/java-ai-area-blog/blob/main/documents/agents/sessions.md) et [rooms.md](https://github.com/philippart-s/java-ai-area-blog/blob/main/documents/agents/rooms.md)), et toujours une conversation qui repart de zéro à chaque appel.
Ce qui change, c'est ce qui les appelle : une boucle, pilotée par un quatrième appel au modèle, le **superviseur**.

À chaque tour de boucle :
 1. 🧑‍✈️ le superviseur reçoit la question, telle qu'elle a été posée, et tout ce que les agents ont répondu jusque-là
 2. 📝 il répond avec un objet JSON : l'agent à appeler et ce qu'il faut lui demander, par exemple `\{"agent": "roomAnalyst", "request": "Which rooms can seat 300 people?"\}`
 3. 🔀 le code appelle l'agent choisi avec cette demande, et ajoute sa réponse à l'historique
 4. 🔁 on recommence, jusqu'à ce que le superviseur réponde `done`

Trois différences avec le workflow de la [partie 7](/blog/2026-12-08-java-and-ai-part7) :
 - 🙅 le code n'extrait plus rien de la question (le sujet, le nombre de personnes) : c'est le superviseur qui la lit et qui rédige la demande de chaque agent
 - 📖 la **description** de chaque agent n'est plus décorative : c'est ce que lit le superviseur pour choisir. Elle fait donc partie du programme, au même titre que le code
 - 🛑 la boucle est **bornée**, à 8 appels d'agents : un modèle qui décide de la suite peut aussi décider de ne jamais s'arrêter

Seul le superviseur voit toute l'histoire : les agents, eux, ne reçoivent que la demande qu'il a rédigée pour eux.

# 🖥️ La base : Bash

On commence, comme d'habitude, avec `curl` et `jq`.

{|
```bash
#!/usr/bin/env bash
#
# Agent supervisor example calling OVHcloud AI Endpoints (gpt-oss-120b).
#
# Three specialised agents answer one question, but this time nobody writes the
# order in which they run: a fourth call, the supervisor, is asked which agent
# should work next and what to ask it. It answers with a JSON object, a case
# dispatches on the agent name, and the loop starts again with what the agent
# replied. Needs curl and jq.
#
# Two consequences, both visible in the output: the supervisor sees the whole
# question and nothing is extracted from it by hand, and it is free to call the
# same agent twice with two different intentions. A run is not reproducible, and
# the loop is bounded so that it cannot go on forever.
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

# How many agent calls the supervisor is allowed before the script gives up. A
# model that decides what happens next can also decide to never stop.
MAX_STEPS=8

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

# The supervisor never answers the question: it picks the next agent. The
# descriptions are what it reads to choose, so they are part of the program.
SUPERVISOR="You coordinate a team of agents. You never answer the question
yourself, you decide which agent works next and what to ask it.

AGENTS:
- sessionFinder: finds the session covering a topic, and the room it is held in
- roomAnalyst: answers any question about the rooms of the venue and their capacity
- advisor: writes the final recommendation, and knows nothing beyond what you give it

Call one agent at a time. You may call the same agent again with a different
request if an answer raises a new question. Call advisor only once you have
gathered every fact the question needs.

Always answer with a single JSON object on one line and nothing else:
{\"agent\": \"<name>\", \"request\": \"<what to ask it>\"}
Reply {\"agent\": \"done\", \"request\": \"\"} only once advisor has answered."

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
# so that the caller can capture it and add it to the transcript.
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

# Everything the agents have said so far. This is the only memory of the run:
# each agent still starts from an empty conversation, only the supervisor sees
# the whole story.
TRANSCRIPT="Nothing yet."
ANSWER=""

for STEP in $(seq 1 "$MAX_STEPS"); do
  # 1) The supervisor decides. It is given the question as it was asked, never a
  #    field extracted from it, plus what the agents have answered so far.
  PLAN=$(ask "$SUPERVISOR" "QUESTION:
$QUESTION

WHAT THE AGENTS HAVE ANSWERED SO FAR:
$TRANSCRIPT")

  # Keep the JSON object and drop whatever the model wrapped it in.
  PLAN=$(echo "$PLAN" | tr -d '\n' | sed 's/.*\({.*}\).*/\1/')
  NAME=$(echo "$PLAN" | jq -r '.agent // empty')
  REQUEST=$(echo "$PLAN" | jq -r '.request // empty')

  echo "===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ ====="
  echo "step $STEP of $MAX_STEPS → $NAME"
  echo

  # 2) The dispatch. This case is all the script decides: which system prompt
  #    goes with the name the model returned.
  case "$NAME" in
    sessionFinder) SYSTEM="$SESSION_FINDER" ;;
    roomAnalyst)   SYSTEM="$ROOM_ANALYST" ;;
    advisor)       SYSTEM="$ADVISOR" ;;
    done)          break ;;
    *)
      echo "The supervisor named no agent we know: $PLAN" >&2
      break
      ;;
  esac

  # 3) The chosen agent runs, and what it said goes back to the supervisor.
  REPLY=$(agent "$NAME" "$SYSTEM" "$REQUEST")
  echo "← $REPLY"
  echo

  TRANSCRIPT="$TRANSCRIPT
- $NAME was asked: $REQUEST
  $NAME answered: $REPLY"

  # The advisor concludes, so its answer is the one worth keeping.
  if [ "$NAME" = "advisor" ]; then
    ANSWER="$REPLY"
  fi
done

echo "===== 🤖 ANSWER 🤖 ====="
echo "${ANSWER:-The supervisor never reached the advisor in $MAX_STEPS steps.}"
```
|}

 - lignes 26 et 27 : la question, la même que dans la [partie 7](/blog/2026-12-08-java-and-ai-part7)
 - ligne 31 : le nombre maximal d'appels d'agents
 - lignes 41 à 58 : les prompts système des trois agents, identiques à ceux de la [partie 7](/blog/2026-12-08-java-and-ai-part7)
 - lignes 62 à 76 : le prompt système du superviseur. Il ne répond jamais à la question, il choisit qui travaille
 - lignes 66 à 68 : la description des agents, la seule chose que le superviseur connaît d'eux. Préciser qu'`advisor` ne connaît rien au-delà de ce qu'on lui donne l'incite à lui transmettre tous les faits
 - lignes 70 à 72 : les règles : un agent à la fois, le droit de rappeler un agent avec une autre demande, et `advisor` seulement une fois tous les faits réunis
 - lignes 74 à 76 : le format de la réponse, un objet JSON sur une ligne, et `done` une fois qu'`advisor` a répondu
 - ligne 110 : l'historique de l'exécution, la seule mémoire de la boucle
 - ligne 113 : la boucle, bornée par `MAX_STEPS`
 - lignes 116 à 120 : le superviseur reçoit la question complète et l'historique
 - lignes 123 à 125 : on garde l'objet JSON (le modèle aime l'entourer d'un bloc Markdown) et on en extrait le nom de l'agent et la demande
 - lignes 133 à 142 : le _dispatch_ : c'est tout ce que décide encore le script, quel prompt système va avec le nom renvoyé par le modèle. `done` arrête la boucle, un nom inconnu aussi
 - ligne 145 : l'agent choisi reçoit la demande rédigée par le superviseur
 - lignes 149 à 151 : la demande et la réponse sont ajoutées à l'historique
 - lignes 154 à 156 : la réponse d'`advisor` est celle que l'on garde
 - ligne 160 : la réponse finale, ou un message si le superviseur n'est jamais arrivé jusqu'à `advisor`

Et voici le résultat :

{|
```text
===== ❓ QUESTION ❓ =====
We expect 300 people for the talk about quantum compilers.
Is its room big enough, and if not, what do you suggest?

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 1 of 8 → advisor

===== 🧩 AGENT advisor 🧩 =====
→ Based on the session and room information for the quantum compilers talk and the room capacities, determine if the current room can accommodate 300 people and, if not, recommend an alternative room that can.
← I’m missing the details about the specific room currently assigned to the quantum compilers talk and the capacities of the available rooms, so I can’t determine whether it will accommodate 300 attendees or suggest an alternative. Please provide the current room name and the capacity list for the other rooms.

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 2 of 8 → sessionFinder

===== 🧩 AGENT sessionFinder 🧩 =====
→ Find the session for the talk titled "quantum compilers" and provide the room name where it is scheduled.
← Sorry, I couldn't find a session with that title.

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 3 of 8 → sessionFinder

===== 🧩 AGENT sessionFinder 🧩 =====
→ Find the session for the talk titled "Quantum Compilers" and give the room name
← Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 4 of 8 → roomAnalyst

===== 🧩 AGENT roomAnalyst 🧩 =====
→ What is the capacity of the Nautilus room, and can you give me a list of all venue rooms with their capacities?
← The Nautilus holds 180 seats; the venue rooms are Nautilus (180), Coral (420), Lagoon (250), and Abyss (90).

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 5 of 8 → advisor

===== 🧩 AGENT advisor 🧩 =====
→ Determine if the Nautilus room (capacity 180) can accommodate 300 attendees for the quantum compilers talk, and if not, recommend an alternative venue room that can hold at least 300 people based on the capacities: Coral (420), Lagoon (250), Abyss (90).
← The Nautilus room, with a capacity of 180, is insufficient for the 300 attendees expected at the quantum compilers talk. A suitable alternative is the Coral room, which can accommodate up to 420 people.

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 6 of 8 → done

===== 🤖 ANSWER 🤖 =====
The Nautilus room, with a capacity of 180, is insufficient for the 300 attendees expected at the quantum compilers talk. A suitable alternative is the Coral room, which can accommodate up to 420 people.
```
|}

Cette exécution montre bien la liberté (et les hésitations 😅) du superviseur :
 - il commence par appeler `advisor`, alors que la consigne lui demande d'attendre d'avoir tous les faits. `advisor` répond honnêtement qu'il lui manque des informations
 - il cherche ensuite le talk « quantum compilers » comme un titre exact, ne le trouve pas, et reformule sa demande
 - il demande à `roomAnalyst` la capacité de Nautilus **et** la liste de toutes les salles : la question que personne n'avait posée dans la [partie 7](/blog/2026-12-08-java-and-ai-part7) 🎉
 - `advisor` reçoit enfin tous les faits, et propose la salle Coral

Six appels d'agents au lieu de trois, et un chemin que personne n'a écrit.

Pour voir le source complet de cet exemple, c'est [ici](https://github.com/philippart-s/java-ai-area-blog/blob/main/00_bash/00.08_AgentSupervisor.sh) 📜.

#### 📽️ Voyons ça en action !
<video controls class="video-centered">
  <source src="bash-agent-supervisor.mov" type="video/quicktime">
</video>

# ☕️ Java

## ✍️ Pure Java

La version Java sans librairie suit exactement le même schéma, avec le `HttpClient` du JDK et Jackson.

{|
```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 26+
//DEPS com.fasterxml.jackson.core:jackson-databind:2.22.4
//
// Agent supervisor example calling OVHcloud AI Endpoints (gpt-oss-120b),
// with the JDK HttpClient and Jackson.
//
// Three specialised agents answer one question, but this time nobody writes the
// order in which they run: a fourth call, the supervisor, is asked which agent
// should work next and what to ask it. It answers with a JSON object, a switch
// dispatches on the agent name, and the loop starts again with what the agent
// replied.
//
// Two consequences, both visible in the output: the supervisor sees the whole
// question and nothing is extracted from it by hand, and it is free to call the
// same agent twice with two different intentions. A run is not reproducible, and
// the loop is bounded so that it cannot go on forever.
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

// How many agent calls the supervisor is allowed before the program gives up. A
// model that decides what happens next can also decide to never stop.
final int MAX_STEPS = 8;

final ObjectMapper MAPPER = new ObjectMapper();
final HttpClient CLIENT = HttpClient.newHttpClient();

void main() throws Exception {
    var question = """
            We expect 300 people for the talk about quantum compilers.
            Is its room big enough, and if not, what do you suggest?""";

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

    // The supervisor never answers the question: it picks the next agent. The
    // descriptions are what it reads to choose, so they are part of the program.
    var supervisor = """
            You coordinate a team of agents. You never answer the question
            yourself, you decide which agent works next and what to ask it.

            AGENTS:
            - sessionFinder: finds the session covering a topic, and the room it is held in
            - roomAnalyst: answers any question about the rooms of the venue and their capacity
            - advisor: writes the final recommendation, and knows nothing beyond what you give it

            Call one agent at a time. You may call the same agent again with a different
            request if an answer raises a new question. Call advisor only once you have
            gathered every fact the question needs.

            Always answer with a single JSON object on one line and nothing else:
            {"agent": "<name>", "request": "<what to ask it>"}
            Reply {"agent": "done", "request": ""} only once advisor has answered.""";

    IO.println("===== ❓ QUESTION ❓ =====");
    IO.println(question);
    IO.println();

    // Everything the agents have said so far. This is the only memory of the run:
    // each agent still starts from an empty conversation, only the supervisor sees
    // the whole story.
    var transcript = new StringBuilder("Nothing yet.");
    String answer = null;

    for (int step = 1; step <= MAX_STEPS; step++) {
        // 1) The supervisor decides. It is given the question as it was asked,
        //    never a field extracted from it, plus the transcript.
        var plan = ask(supervisor, """
                QUESTION:
                %s

                WHAT THE AGENTS HAVE ANSWERED SO FAR:
                %s""".formatted(question, transcript));

        var decision = decision(plan);
        var name = decision.path("agent").asText("");
        var request = decision.path("request").asText("");

        IO.println("===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====");
        IO.println("step " + step + " of " + MAX_STEPS + " → " + name);
        IO.println();

        if (name.equals("done")) {
            break;
        }

        // 2) The dispatch. This switch is all the program decides: which system
        //    prompt goes with the name the model returned.
        var systemPrompt = switch (name) {
            case "sessionFinder" -> sessionFinder;
            case "roomAnalyst" -> roomAnalyst;
            case "advisor" -> advisor;
            default -> null;
        };

        if (systemPrompt == null) {
            IO.println("The supervisor named no agent we know: " + plan);
            break;
        }

        // 3) The chosen agent runs, and what it said goes back to the supervisor.
        var reply = agent(name, systemPrompt, request);
        IO.println("← " + reply);
        IO.println();

        transcript.append("\n- ").append(name).append(" was asked: ").append(request)
                .append("\n  ").append(name).append(" answered: ").append(reply);

        // The advisor concludes, so its answer is the one worth keeping.
        if (name.equals("advisor")) {
            answer = reply;
        }
    }

    IO.println("===== 🤖 ANSWER 🤖 =====");
    IO.println(answer != null ? answer
            : "The supervisor never reached the advisor in " + MAX_STEPS + " steps.");
}

// The supervisor is asked for a JSON object, and a model likes to wrap one in a
// markdown fence: what lies between the first brace and the last one is parsed,
// the rest is dropped. An answer holding no object at all yields an empty node,
// whose agent name matches nothing in the switch.
JsonNode decision(String plan) throws Exception {
    var start = plan.indexOf('{');
    var end = plan.lastIndexOf('}');

    return start < 0 || end < start
            ? MAPPER.createObjectNode()
            : MAPPER.readTree(plan.substring(start, end + 1));
}

// Calls one agent: prints the banner and what it receives, returns its answer so
// that the caller can add it to the transcript.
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

 - ligne 37 : le nombre maximal d'appels d'agents
 - lignes 56 à 76 : les prompts système des trois agents, inchangés
 - lignes 80 à 95 : le prompt système du superviseur, avec la description des agents, les règles et le format JSON attendu
 - ligne 104 : l'historique de l'exécution
 - ligne 107 : la boucle bornée
 - lignes 110 à 115 : le superviseur reçoit la question complète et l'historique
 - lignes 117 à 119 : la décision, lue avec Jackson
 - lignes 125 à 127 : `done` arrête la boucle
 - lignes 131 à 141 : le _dispatch_ avec un `switch` sur le nom renvoyé par le modèle. Un nom inconnu arrête la boucle
 - ligne 144 : l'agent choisi reçoit la demande rédigée par le superviseur
 - lignes 148 et 149 : la demande et la réponse sont ajoutées à l'historique
 - lignes 166 à 173 : on ne garde que ce qui se trouve entre la première et la dernière accolade, pour se débarrasser d'un éventuel bloc Markdown autour du JSON
 - lignes 186 à 198 : l'appel au modèle, avec une conversation vide à chaque fois

{|
```text
===== ❓ QUESTION ❓ =====
We expect 300 people for the talk about quantum compilers.
Is its room big enough, and if not, what do you suggest?

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 1 of 8 → sessionFinder

===== 🧩 AGENT sessionFinder 🧩 =====
→ Find the session covering a talk about quantum compilers and the room it is held in.
← Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 2 of 8 → roomAnalyst

===== 🧩 AGENT roomAnalyst 🧩 =====
→ What is the capacity of the Nautilus room?
← The Nautilus room has a capacity of 180 seats.

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 3 of 8 → roomAnalyst

===== 🧩 AGENT roomAnalyst 🧩 =====
→ Which rooms have a capacity of at least 300 seats?
← Coral has a capacity of 420 seats.

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 4 of 8 → advisor

===== 🧩 AGENT advisor 🧩 =====
→ Write a recommendation stating that the Nautilus room (capacity 180) is insufficient for the expected 300 attendees of the quantum compilers talk, and suggest moving the session to the Coral room (capacity 420).
← The Nautilus room, which holds only 180 people, cannot accommodate the expected 300 attendees for the quantum compilers talk. Therefore, it is recommended to relocate the session to the Coral room, whose capacity of 420 comfortably meets the attendance needs.

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 5 of 8 → done

===== 🤖 ANSWER 🤖 =====
The Nautilus room, which holds only 180 people, cannot accommodate the expected 300 attendees for the quantum compilers talk. Therefore, it is recommended to relocate the session to the Coral room, whose capacity of 420 comfortably meets the attendance needs.
```
|}

Cette fois, le superviseur suit un chemin plus direct pour trouver la salle Coral.

Pour voir le source complet de cet exemple, c'est [ici](https://github.com/philippart-s/java-ai-area-blog/blob/main/01_pure_java/_01_09_AgentSupervisor.java) 📜.

#### 📽️ Voyons ça en action !
<video controls class="video-centered">
  <source src="java-agent-supervisor.mov" type="video/quicktime">
</video>

## 🛠️ Avec le SDK OpenAI

Comme dans la [partie 7](/blog/2026-12-08-java-and-ai-part7), le SDK OpenAI n'a pas de notion d'agent utilisable avec AI Endpoints, on écrit donc la boucle nous-mêmes.
Par contre, il apporte quelque chose de bien utile pour le superviseur : les **structured outputs**.
Plutôt que de demander du JSON dans le prompt et de le parser à la main, on décrit la réponse attendue avec un `record`, et le SDK s'occupe du reste.

{|
```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 26+
//DEPS com.openai:openai-java:4.94.0
// The SDK logs the local validation of the response schema through SLF4J,
// which warns three times at startup when it finds no provider.
//DEPS org.slf4j:slf4j-nop:2.0.20
//
// Agent supervisor example calling OVHcloud AI Endpoints (gpt-oss-120b)
// through the official OpenAI Java SDK (https://github.com/openai/openai-java).
//
// Three specialised agents answer one question, but this time nobody writes the
// order in which they run: a fourth call, the supervisor, is asked which agent
// should work next and what to ask it. Its answer comes back as a record, not as
// a string to parse: the SDK derives a JSON schema from Decision, sends it with
// the request and binds the reply to it. A switch dispatches on the agent name,
// and the loop starts again with what the agent replied.
//
// Two consequences, both visible in the output: the supervisor sees the whole
// question and nothing is extracted from it by hand, and it is free to call the
// same agent twice with two different intentions. A run is not reproducible, and
// the loop is bounded so that it cannot go on forever.
//
// Docs: https://www.ovhcloud.com/en/public-cloud/ai-endpoints/catalog/gpt-oss-120b/
// Docs: https://platform.openai.com/docs/guides/structured-outputs

import com.fasterxml.jackson.annotation.JsonPropertyDescription;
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

// How many agent calls the supervisor is allowed before the program gives up. A
// model that decides what happens next can also decide to never stop.
final int MAX_STEPS = 8;

// The agents the supervisor may name, and the word that ends the run. As an enum
// it becomes a closed list in the JSON schema: no other value can come back.
enum AgentName { sessionFinder, roomAnalyst, advisor, done }

// What the supervisor is required to answer. The descriptions travel with the
// schema, so they are part of what the model reads.
record Decision(
        @JsonPropertyDescription("The agent to run next, or done once advisor has answered") AgentName agent,
        @JsonPropertyDescription("What to ask that agent, empty when done") String request) {}

void main() throws Exception {
    var question = """
            We expect 300 people for the talk about quantum compilers.
            Is its room big enough, and if not, what do you suggest?""";

    // The knowledge of the agents, read from disk and pasted into their system
    // prompt. Relative to the current directory: run.sh cd's into this directory.
    var documentsDir = Path.of("..", "documents", "agents");
    var sessions = Files.readString(documentsDir.resolve("sessions.md"));
    var rooms = Files.readString(documentsDir.resolve("rooms.md"));

    // One system prompt per agent: the role, the format expected, and the data. The
    // ban on outside knowledge matters — the conference is fictional and the model
    // will happily invent a plausible programme if it is not told to abstain.
    var sessionFinderPrompt = """
            You are the session finder of a conference programme.
            Use only the programme below, never your own knowledge.
            Answer with a single line and nothing else: title | speaker | room | slot

            PROGRAMME:
            %s""".formatted(sessions);

    var roomAnalystPrompt = """
            You are the room analyst of a conference venue.
            Use only the room list below, never your own knowledge.
            Answer in one short sentence of plain text, and always give the figures.

            ROOMS:
            %s""".formatted(rooms);

    var advisorPrompt = """
            You are advising the organiser of a conference.
            Use only the facts given in the message, never your own knowledge.
            Answer in two or three sentences. If a fact you would need is not in the
            message, say that it is missing rather than guessing it.""";

    // The supervisor never answers the question: it picks the next agent. The
    // descriptions are what it reads to choose, so they are part of the program.
    // Nothing here asks for JSON: the shape of the answer is the record.
    var supervisor = """
            You coordinate a team of agents. You never answer the question
            yourself, you decide which agent works next and what to ask it.

            AGENTS:
            - sessionFinder: finds the session covering a topic, and the room it is held in
            - roomAnalyst: answers any question about the rooms of the venue and their capacity
            - advisor: writes the final recommendation, and knows nothing beyond what you give it

            Call one agent at a time. You may call the same agent again with a different
            request if an answer raises a new question. Call advisor only once you have
            gathered every fact the question needs.

            Answer done, with an empty request, only once advisor has answered.""";

    IO.println("===== ❓ QUESTION ❓ =====");
    IO.println(question);
    IO.println();

    // Everything the agents have said so far. This is the only memory of the run:
    // each agent still starts from an empty conversation, only the supervisor sees
    // the whole story.
    var transcript = new StringBuilder("Nothing yet.");
    String answer = null;

    for (int step = 1; step <= MAX_STEPS; step++) {
        // 1) The supervisor decides. It is given the question as it was asked,
        //    never a field extracted from it, plus the transcript.
        var decision = decide(supervisor, """
                QUESTION:
                %s

                WHAT THE AGENTS HAVE ANSWERED SO FAR:
                %s""".formatted(question, transcript));

        IO.println("===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====");
        IO.println("step " + step + " of " + MAX_STEPS + " → " + decision.agent());
        IO.println();

        // 2) The dispatch. This switch is all the program decides: which system
        //    prompt goes with the name the model returned. It needs no branch for
        //    a name we do not know, because the schema allows no other.
        var systemPrompt = switch (decision.agent()) {
            case sessionFinder -> sessionFinderPrompt;
            case roomAnalyst -> roomAnalystPrompt;
            case advisor -> advisorPrompt;
            case done -> null;
        };

        if (systemPrompt == null) {
            break;
        }

        // 3) The chosen agent runs, and what it said goes back to the supervisor.
        var reply = agent(decision.agent().name(), systemPrompt, decision.request());
        IO.println("← " + reply);
        IO.println();

        transcript.append("\n- ").append(decision.agent()).append(" was asked: ").append(decision.request())
                .append("\n  ").append(decision.agent()).append(" answered: ").append(reply);

        // The advisor concludes, so its answer is the one worth keeping, and the
        // run ends here. done is in the enum and the supervisor is told to use it,
        // but a schema with strict validation costs this model its instruction
        // following: it keeps naming an agent. The loop does not rely on it.
        if (decision.agent() == AgentName.advisor) {
            answer = reply;
            break;
        }
    }

    IO.println("===== 🤖 ANSWER 🤖 =====");
    IO.println(answer != null ? answer
            : "The supervisor never reached the advisor in " + MAX_STEPS + " steps.");
}

// Asks the supervisor what happens next. responseFormat(Decision.class) turns the
// record into a JSON schema the endpoint enforces, and the SDK hands back the
// record itself: nothing to parse, and no answer that fails to fit the shape.
Decision decide(String systemPrompt, String userMessage) {
    var params = ChatCompletionCreateParams.builder()
            .model(MODEL)
            .addSystemMessage(systemPrompt)
            .addUserMessage(userMessage)
            .responseFormat(Decision.class)
            .build();

    return CLIENT.chat().completions().create(params)
            .choices().getFirst()
            .message().content().orElseThrow();
}

// Calls one agent: prints the banner and what it receives, returns its answer so
// that the caller can add it to the transcript.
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

 - ligne 47 : les noms possibles, dans une `enum` : dans le schéma JSON, ils deviennent une liste fermée, aucune autre valeur ne peut revenir
 - lignes 51 à 53 : la réponse attendue du superviseur, un `record`. Les descriptions des champs voyagent avec le schéma, le modèle les lit
 - lignes 94 à 107 : le prompt système du superviseur, qui ne parle plus de JSON : la forme de la réponse, c'est le `record`
 - lignes 122 à 127 : le superviseur décide, et on récupère directement un `Decision`
 - lignes 136 à 141 : le `switch` porte sur l'`enum` : pas besoin de cas pour un nom inconnu, le schéma n'en autorise aucun
 - lignes 159 à 162 : la boucle s'arrête dès qu'`advisor` a répondu
 - lignes 173 à 184 : `responseFormat(Decision.class)` transforme le `record` en schéma JSON strict, imposé par l'endpoint, et le SDK renvoie le `record` rempli

> ⚠️ Pourquoi s'arrêter sur `advisor` plutôt que d'attendre `done` ? Parce qu'avec un schéma strict, `gpt-oss-120b` suit beaucoup moins bien les consignes du prompt : la forme de la réponse est garantie, mais il ne renvoie jamais `done` et continue de nommer des agents. Le code ne s'appuie donc pas dessus.

{|
```text
===== ❓ QUESTION ❓ =====
We expect 300 people for the talk about quantum compilers.
Is its room big enough, and if not, what do you suggest?

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 1 of 8 → sessionFinder

===== 🧩 AGENT sessionFinder 🧩 =====
→ Find the session that covers the topic 'quantum compilers' and tell me the room it is held in.
← Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 2 of 8 → roomAnalyst

===== 🧩 AGENT roomAnalyst 🧩 =====
→ What is the seating capacity of the room named Nautilus, and which other rooms at the venue have a capacity of at least 300 people?
← Nautilus seats 180, and the only other room with a capacity of 300 or more is Coral, which holds 420 seats.

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 3 of 8 → advisor

===== 🧩 AGENT advisor 🧩 =====
→ Provide a concise answer to the user: confirm that the current room (Nautilus) with 180 seats is insufficient for 300 attendees, and recommend moving the quantum compilers talk to the Coral room, which seats 420. Optionally note that Coral is the only venue room with capacity ≥300.
← The Nautilus room (180 seats) cannot accommodate 300 attendees. Move the quantum‑compilers talk to the Coral room, which seats 420; it is the only venue room with a capacity of 300 or more.

===== 🤖 ANSWER 🤖 =====
The Nautilus room (180 seats) cannot accommodate 300 attendees. Move the quantum‑compilers talk to the Coral room, which seats 420; it is the only venue room with a capacity of 300 or more.
```
|}

La boucle s'arrête dès qu'`advisor` a répondu, sans attendre de `done` (qui, de toute façon, ne serait jamais venu).

Pour voir le source complet de cet exemple, c'est [ici](https://github.com/philippart-s/java-ai-area-blog/blob/main/02_sdk_java/_02_09_AgentSupervisor.java) 📜.

#### 📽️ Voyons ça en action !
<video controls class="video-centered">
  <source src="java-sdk-agent-supervisor.mov" type="video/quicktime">
</video>

## 🦜 Avec LangChain4j

Avec LangChain4j, plus de boucle à écrire : le module [langchain4j-agentic](https://docs.langchain4j.dev/tutorials/agents) propose un `supervisorBuilder()`.
Il ajoute un **planner**, un appel au modèle avant chaque agent, qui choisit l'agent suivant et les arguments à lui passer.

{|
```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 26+
//DEPS dev.langchain4j:langchain4j:1.22.0
//DEPS dev.langchain4j:langchain4j-open-ai:1.22.0
//DEPS dev.langchain4j:langchain4j-agentic:1.22.0-beta32
//DEPS org.slf4j:slf4j-nop:2.0.20
//
// Agent supervisor example calling OVHcloud AI Endpoints (gpt-oss-120b)
// through LangChain4j agentic (https://github.com/langchain4j/langchain4j).
//
// Three specialised agents answer one question, but nobody writes the order in
// which they run. supervisorBuilder() adds a planner: an extra call to the model
// that picks the agent to run next and the arguments to hand it. The description
// of an agent is what the planner reads to choose, so it is part of the program,
// and the supervisor is given the whole question instead of fields extracted
// from it by hand.
//
// The planner is free to call the same agent twice with two different
// intentions, so a run is not reproducible. maxAgentsInvocations bounds it.
//
// The agentic module is still in beta and its version is not the one of the core
// library.
//
// Docs: https://www.ovhcloud.com/en/public-cloud/ai-endpoints/catalog/gpt-oss-120b/
// Docs: https://docs.langchain4j.dev/tutorials/agents

import dev.langchain4j.agentic.Agent;
import dev.langchain4j.agentic.AgenticServices;
import dev.langchain4j.agentic.observability.AgentListener;
import dev.langchain4j.agentic.observability.AgentRequest;
import dev.langchain4j.agentic.observability.AgentResponse;
import dev.langchain4j.agentic.supervisor.SupervisorAgent;
import dev.langchain4j.model.chat.ChatModel;
import dev.langchain4j.model.openai.OpenAiChatModel;
import dev.langchain4j.service.UserMessage;
import dev.langchain4j.service.V;

import java.time.Duration;

// How many agents the planner is allowed to call before the run gives up. A model
// that decides what happens next can also decide to never stop.
final int MAX_STEPS = 8;

// Counts the agents the planner has called, for the banner only.
int step = 0;

// The three agents. Each one takes a single free-form argument, because the
// planner writes it: nothing is read from what another agent has produced. The
// description is what the planner is shown to choose between them, and the
// argument name is shown with it.
//
// The interfaces are public because the framework invokes their methods by
// reflection: package-private ones are rejected with an IllegalAccessException.
public interface SessionFinder {
    @UserMessage("{{topic}}")
    @Agent(name = "sessionFinder",
            description = "Finds the session covering a topic, and the room it is held in",
            outputKey = "session")
    String findSession(@V("topic") String topic);
}

public interface RoomAnalyst {
    @UserMessage("{{roomQuestion}}")
    @Agent(name = "roomAnalyst",
            description = "Answers any question about the rooms of the venue and their capacity",
            outputKey = "roomFacts")
    String analyse(@V("roomQuestion") String roomQuestion);
}

public interface Advisor {
    @UserMessage("{{brief}}")
    @Agent(name = "advisor",
            description = "Writes the final recommendation, and knows nothing beyond what you give it",
            outputKey = "recommendation")
    String advise(@V("brief") String brief);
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

    // The knowledge of the agents, read from disk and pasted into their system
    // prompt. Relative to the current directory: run.sh cd's into this directory.
    var documentsDir = Path.of("..", "documents", "agents");
    var sessions = Files.readString(documentsDir.resolve("sessions.md"));
    var rooms = Files.readString(documentsDir.resolve("rooms.md"));

    // The planner calls this model too, once before every agent, so the run is
    // well past the one-minute default of LangChain4j.
    ChatModel chatModel = OpenAiChatModel.builder()
            .baseUrl(baseUrl)
            .apiKey(token)
            .modelName(model)
            .timeout(Duration.ofMinutes(3))
            // .logRequests(true)
            // .logResponses(true)
            .build();

    // The listener prints what an agent receives and returns. The decision of the
    // planner is not an event of its own: it is read off the invocation it causes,
    // since the agent about to run and its arguments are exactly what was decided.
    AgentListener listener = new AgentListener() {
        @Override
        public void beforeAgentInvocation(AgentRequest request) {
            IO.println("===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====");
            IO.println("step " + (++step) + " of " + MAX_STEPS + " → " + request.agentName());
            IO.println();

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

    // The supervisor: the three agents it may call, and the bound. Nothing here
    // says in which order they run, or how many times each one does.
    SupervisorAgent supervisor = AgenticServices.supervisorBuilder()
            .chatModel(chatModel)
            .subAgents(sessionFinder, roomAnalyst, advisor)
            .maxAgentsInvocations(MAX_STEPS)
            .outputKey("recommendation")
            .build();

    IO.println("===== ❓ QUESTION ❓ =====");
    IO.println(question);
    IO.println();

    // The whole question goes in, not a field pulled out of it beforehand. The
    // banners are printed during this call, hence the answer kept aside.
    var answer = supervisor.invoke(question);

    IO.println("===== 🤖 ANSWER 🤖 =====");
    IO.println(answer);
}
```
|}

 - ligne 42 : le nombre maximal d'appels d'agents
 - lignes 54 à 76 : les trois agents. Contrairement à la [partie 7](/blog/2026-12-08-java-and-ai-part7), chacun ne prend qu'un seul argument, en texte libre (`topic`, `roomQuestion`, `brief`), car c'est le planner qui l'écrit : aucun agent ne lit ce qu'un autre a produit
 - lignes 57, 65 et 73 : la description de chaque agent, et le nom de son argument, sont ce que le planner voit pour choisir
 - ligne 101 : un appel au planner avant chaque agent : on dépasse largement la minute de timeout par défaut
 - lignes 109 à 125 : le _listener_. La décision du planner n'est pas un événement à part entière, mais l'agent sur le point d'être appelé et ses arguments sont exactement ce qui a été décidé : la bannière du superviseur est donc affichée dans `beforeAgentInvocation` (lignes 111 à 118)
 - lignes 130 à 162 : la création des trois agents, avec leurs prompts système et leurs données, comme dans la [partie 7](/blog/2026-12-08-java-and-ai-part7)
 - lignes 166 à 171 : le superviseur : les agents qu'il peut appeler et la borne (`maxAgentsInvocations`). Rien ne dit dans quel ordre, ni combien de fois
 - ligne 179 : le superviseur reçoit la question complète

{|
```text
===== ❓ QUESTION ❓ =====
We expect 300 people for the talk about quantum compilers.
Is its room big enough, and if not, what do you suggest?

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 1 of 8 → sessionFinder

===== 🧩 AGENT sessionFinder 🧩 =====
→ topic = quantum compilers
← Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 2 of 8 → sessionFinder

===== 🧩 AGENT sessionFinder 🧩 =====
→ topic = quantum compilers
← Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 3 of 8 → roomAnalyst

===== 🧩 AGENT roomAnalyst 🧩 =====
→ roomQuestion = What is the capacity of the Nautilus room and which rooms can accommodate 300 people?
← The Nautilus holds 180 seats, and only the Coral room (420 seats) can accommodate 300 people.

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 4 of 8 → advisor

===== 🧩 AGENT advisor 🧩 =====
→ brief = The talk on quantum compilers expects 300 attendees. The assigned Nautilus room seats only 180, which is insufficient. Recommend relocating the session to the Coral room, which has 420 seats and can comfortably accommodate the audience.
← The quantum compilers talk expects 300 attendees, exceeding the Nautilus room’s 180‑seat capacity. Since the Coral room offers 420 seats, it can comfortably accommodate the audience. I recommend moving the session to the Coral room.

===== 🤖 ANSWER 🤖 =====
The quantum compilers talk expects 300 attendees, exceeding the Nautilus room’s 180‑seat capacity. Since the Coral room offers 420 seats, it can comfortably accommodate the audience. I recommend moving the session to the Coral room.
```
|}

Deux appels à sessionFinder alors qu'un seul suffit 🤷‍♂️.
Les arguments affichés sont ceux que le planner a rédigés lui-même : `topic`, `roomQuestion` et `brief`.

Pour voir le source complet de cet exemple, c'est [ici](https://github.com/philippart-s/java-ai-area-blog/blob/main/03_langchain4j/_03_10_AgentSupervisor.java) 📜.

#### 📽️ Voyons ça en action !
<video controls class="video-centered">
  <source src="langchain4j-agent-supervisor.mov" type="video/quicktime">
</video>

## ⚡️ Avec Quarkus

Avec Quarkus, la séquence `@SequenceAgent` de la [partie 7](/blog/2026-12-08-java-and-ai-part7) devient un `@SupervisorAgent`.
Cette fois, il faut un fichier de configuration dédié, `supervisor.properties`, monté comme `application.properties` par JBang :

{|
```properties
# Used by the agent supervisor example only, mounted as application.properties by
# its //FILES directive. The other examples of this directory keep
# application.properties.

quarkus.banner.enabled=false
quarkus.log.level=WARN

quarkus.langchain4j.openai.base-url=https://oai.endpoints.kepler.ai.cloud.ovh.net/v1
quarkus.langchain4j.openai.api-key=${OVH_AI_ENDPOINTS_ACCESS_TOKEN}
quarkus.langchain4j.openai.chat-model.model-name=gpt-oss-120b
# The planner picks an agent and writes its arguments in one structured answer,
# which takes it well past the ten-second default.
quarkus.langchain4j.openai.timeout=3m

# The planner remembers the whole run through its chat memory, one exchange per
# agent it has called, so the window has to be wider than the bound on the number
# of agent invocations.
quarkus.langchain4j.chat-memory.type=MESSAGE_WINDOW
quarkus.langchain4j.chat-memory.memory-window.max-messages=20

# Uncomment to log the raw requests/responses:
#quarkus.langchain4j.openai.log-requests=true
#quarkus.langchain4j.openai.log-responses=true
```
|}

 - ligne 13 : le planner choisit un agent et rédige ses arguments en une seule réponse structurée, ce qui dépasse largement les 10 secondes de timeout par défaut
 - lignes 18 et 19 : le planner se souvient de toute l'exécution grâce à sa mémoire de conversation, un échange par agent appelé : la fenêtre doit être plus large que la borne du nombre d'appels

Et le code :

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
// Agent supervisor example calling OVHcloud AI Endpoints (gpt-oss-120b)
// through Quarkus + quarkus-langchain4j
// (https://github.com/quarkiverse/quarkus-langchain4j).
//
// Single-file Quarkus application run by JBang. Three specialised agents answer
// one question, but nobody writes the order in which they run: @SupervisorAgent
// adds a planner, an extra call to the model that picks the agent to run next
// and the arguments to hand it. The description of an agent is what the planner
// reads to choose, so it is part of the program, and the supervisor is given the
// whole question instead of fields extracted from it by hand.
//
// The planner is free to call the same agent twice with two different
// intentions, so a run is not reproducible. maxAgentsInvocations bounds it.
//
// Docs: https://www.ovhcloud.com/en/public-cloud/ai-endpoints/catalog/gpt-oss-120b/
// Docs: https://docs.quarkiverse.io/quarkus-langchain4j/dev/agentic.html

//FILES application.properties=supervisor.properties

import dev.langchain4j.agentic.Agent;
import dev.langchain4j.agentic.declarative.SupervisorAgent;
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
import jakarta.inject.Named;

import java.io.IOException;
import java.io.UncheckedIOException;
import java.nio.file.Files;
import java.nio.file.Path;

@QuarkusMain
public class _04_09_AgentSupervisor implements QuarkusApplication {

    // How many agents the planner is allowed to call before the run gives up. A
    // model that decides what happens next can also decide to never stop.
    static final int MAX_STEPS = 8;

    // The agents are nested, and public, because the framework invokes their
    // methods by reflection: a package-private interface is rejected with an
    // IllegalAccessException, and a file may hold only one public top-level type.

    // The markdown the agents work from, exposed as a CDI bean so that Qute can
    // read it in a system prompt with {cdi:documents.sessions}. It deliberately
    // stays out of the agent signatures: every parameter of an agent is an
    // argument the planner is shown and fills in itself, and it would overwrite
    // these two files with whatever it writes.
    @Named("documents")
    @ApplicationScoped
    public static class ConferenceDocuments {

        // Relative to the current directory: run.sh cd's into this directory.
        private final String sessions = read("sessions.md");
        private final String rooms = read("rooms.md");

        public String getSessions() {
            return sessions;
        }

        public String getRooms() {
            return rooms;
        }

        private static String read(String file) {
            try {
                return Files.readString(Path.of("..", "documents", "agents", file));
            } catch (IOException e) {
                throw new UncheckedIOException(e);
            }
        }
    }

    // The three agents. Each one takes a single free-form argument, written by the
    // planner: nothing is read from what another agent has produced.
    //
    // The ban on outside knowledge matters — the conference is fictional and the
    // model will happily invent a plausible programme if it is not told to abstain.
    public interface SessionFinder {
        @SystemMessage("""
                You are the session finder of a conference programme.
                Use only the programme below, never your own knowledge.
                Answer with a single line and nothing else: title | speaker | room | slot

                PROGRAMME:
                {cdi:documents.sessions}""")
        @UserMessage("{topic}")
        @Agent(name = "sessionFinder",
                description = "Finds the session covering a topic, and the room it is held in",
                outputKey = "session")
        String findSession(@V("topic") String topic);
    }

    public interface RoomAnalyst {
        @SystemMessage("""
                You are the room analyst of a conference venue.
                Use only the room list below, never your own knowledge.
                Answer in one short sentence of plain text, and always give the figures.

                ROOMS:
                {cdi:documents.rooms}""")
        @UserMessage("{roomQuestion}")
        @Agent(name = "roomAnalyst",
                description = "Answers any question about the rooms of the venue and their capacity",
                outputKey = "roomFacts")
        String analyse(@V("roomQuestion") String roomQuestion);
    }

    public interface Advisor {
        @SystemMessage("""
                You are advising the organiser of a conference.
                Use only the facts given in the message, never your own knowledge.
                Answer in two or three sentences. If a fact you would need is not in the
                message, say that it is missing rather than guessing it.""")
        @UserMessage("{brief}")
        @Agent(name = "advisor",
                description = "Writes the final recommendation, and knows nothing beyond what you give it",
                outputKey = "recommendation")
        String advise(@V("brief") String brief);
    }

    // The supervisor: the three agents it may call, and the bound. Nothing here
    // says in which order they run, or how many times each one does. The planner
    // reads the question under the key "request".
    public interface ConferenceSupervisor {
        @SupervisorAgent(name = "conferenceSupervisor", outputKey = "recommendation",
                maxAgentsInvocations = MAX_STEPS,
                subAgents = {SessionFinder.class, RoomAnalyst.class, Advisor.class})
        String plan(@V("request") String request);
    }

    // Any AgentListener bean is picked up by the extension. The decision of the
    // planner is not an event of its own: it is read off the invocation it causes,
    // since the agent about to run and its arguments are exactly what was decided.
    // The supervisor is an agent too and would announce itself, hence the name
    // skipped.
    @ApplicationScoped
    public static class SupervisorListener implements AgentListener {

        // Counts the agents the planner has called, for the banner only.
        private int step = 0;

        @Override
        public void beforeAgentInvocation(AgentRequest request) {
            if ("conferenceSupervisor".equals(request.agentName())) {
                return;
            }

            IO.println("===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====");
            IO.println("step " + (++step) + " of " + MAX_STEPS + " → " + request.agentName());
            IO.println();

            IO.println("===== 🧩 AGENT " + request.agentName() + " 🧩 =====");
            request.inputs().forEach((key, value) -> IO.println("→ " + key + " = " + value));
        }

        @Override
        public void afterAgentInvocation(AgentResponse response) {
            if ("conferenceSupervisor".equals(response.agentName())) {
                return;
            }

            IO.println("← " + response.output());
            IO.println();
        }
    }

    @Inject
    ConferenceSupervisor supervisor;

    // @ActivateRequestContext makes the CDI request scope available for the call.
    @Override
    @ActivateRequestContext
    public int run(String... args) {
        var question = """
                We expect 300 people for the talk about quantum compilers.
                Is its room big enough, and if not, what do you suggest?""";

        IO.println("===== ❓ QUESTION ❓ =====");
        IO.println(question);
        IO.println();

        // The whole question goes in, not a field pulled out of it beforehand. The
        // banners are printed during this call, hence the answer kept aside.
        var answer = supervisor.plan(question);

        IO.println("===== 🤖 ANSWER 🤖 =====");
        IO.println(answer);
        return 0;
    }
}
```
|}

 - ligne 26 : `supervisor.properties` est monté comme `application.properties`
 - ligne 53 : le nombre maximal d'appels d'agents
 - lignes 64 à 87 : les deux fichiers Markdown, exposés par un bean CDI nommé `documents`. 
 - lignes 101 et 116 : les prompts système lisent les fichiers avec `\{cdi:documents.sessions\}` et `\{cdi:documents.rooms\}`, une expression Qute qui appelle le bean
 - lignes 94 à 135 : les trois agents, avec un seul argument en texte libre, rédigé par le planner, et une description qu'il lit pour choisir
 - lignes 140 à 145 : le superviseur, déclaré avec `@SupervisorAgent`, la liste des agents et la borne. Le planner lit la question sous la clé `request` (ligne 144)
 - lignes 152 à 181 : le listener, un bean CDI détecté par l'extension, qui affiche la décision du superviseur juste avant l'agent. Le superviseur étant lui-même un agent, on l'ignore par son nom
 - ligne 200 : le superviseur reçoit la question complète

{|
```text
===== ❓ QUESTION ❓ =====
We expect 300 people for the talk about quantum compilers.
Is its room big enough, and if not, what do you suggest?

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 1 of 8 → sessionFinder

===== 🧩 AGENT sessionFinder 🧩 =====
→ topic = quantum compilers
← Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 2 of 8 → roomAnalyst

===== 🧩 AGENT roomAnalyst 🧩 =====
→ roomQuestion = What is the capacity of the room Nautilus?
← Nautilus has a capacity of 180 seats.

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 3 of 8 → roomAnalyst

===== 🧩 AGENT roomAnalyst 🧩 =====
→ roomQuestion = Which rooms at the venue have a capacity of at least 300 people?
← Only Coral meets that threshold, with a capacity of 420 seats.

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 4 of 8 → advisor

===== 🧩 AGENT advisor 🧩 =====
→ brief = The quantum compilers talk is scheduled in the Nautilus room, which holds only 180 people, but we expect 300 attendees. The only venue room with sufficient capacity is Coral, which can accommodate 420 people. Recommend moving the talk to Coral.
← The Nautilus room’s capacity of 180 is far below the expected 300 attendees for the quantum compilers talk, which would cause overcrowding. Since the Coral room can accommodate up to 420 people, moving the talk there will comfortably meet the demand. I recommend relocating the session to the Coral room.

===== 🤖 ANSWER 🤖 =====
The Nautilus room’s capacity of 180 is far below the expected 300 attendees for the quantum compilers talk, which would cause overcrowding. Since the Coral room can accommodate up to 420 people, moving the talk there will comfortably meet the demand. I recommend relocating the session to the Coral room.
```
|}

Deux questions différentes à `roomAnalyst`, puis `advisor` avec tous les faits.

Pour voir le source complet de cet exemple, c'est [ici](https://github.com/philippart-s/java-ai-area-blog/blob/main/04_quarkus/_04_09_AgentSupervisor.java) 📜.

#### 📽️ Voyons ça en action !
<video controls class="video-centered">
  <source src="quarkus-agent-supervisor.mov" type="video/quicktime">
</video>

## ☘️ Avec Spring AI

Spring AI n'a toujours pas de module dédié aux agents : sa page [Building Effective Agents](https://docs.spring.io/spring-ai/reference/api/effective-agents.html) écrit ces patterns avec le `ChatClient` classique.
On écrit donc la boucle à la main, comme en Java pur, mais en profitant de la conversion de la réponse en `record` avec `entity()`.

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
// Agent supervisor example calling OVHcloud AI Endpoints (gpt-oss-120b)
// through Spring AI (https://docs.spring.io/spring-ai/reference/).
//
// Single-file Spring Boot application run by JBang. Three specialised agents
// answer one question, but nobody writes the order in which they run: a fourth
// call, the supervisor, is asked which agent should work next and what to ask
// it. Its answer comes back as a record — entity(Decision.class) derives a JSON
// schema from it, adds it to the prompt and binds the reply — and a switch
// dispatches on the agent name. There is no agent type in Spring AI, and its own
// documentation writes this pattern with the ordinary client.
//
// The supervisor sees the whole question, nothing is extracted from it by hand,
// and it may call the same agent twice with two different intentions. A run is
// not reproducible, and the loop is bounded so that it cannot go on forever.
//
// Docs: https://www.ovhcloud.com/en/public-cloud/ai-endpoints/catalog/gpt-oss-120b/
// Docs: https://docs.spring.io/spring-ai/reference/api/structured-output-converter.html

//FILES application.properties

import com.fasterxml.jackson.annotation.JsonPropertyDescription;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.openai.OpenAiChatModel.ResponseFormat;
import org.springframework.ai.openai.OpenAiChatOptions;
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
public class _05_09_AgentSupervisor {

    // How many agent calls the supervisor is allowed before the program gives up.
    // A model that decides what happens next can also decide to never stop.
    static final int MAX_STEPS = 8;

    // The agents the supervisor may name, and the word that ends the run. As an
    // enum it becomes a closed list in the JSON schema.
    public enum AgentName { sessionFinder, roomAnalyst, advisor, done }

    // What the supervisor is required to answer. The descriptions travel with the
    // schema, so they are part of what the model reads.
    public record Decision(
            @JsonPropertyDescription("The agent to run next, or done once advisor has answered") AgentName agent,
            @JsonPropertyDescription("What to ask that agent, empty when done") String request) {
    }

    public static void main(String[] args) {
        SpringApplication.run(_05_09_AgentSupervisor.class, args);
    }

    @Bean
    CommandLineRunner run(ChatClient.Builder builder) {
        return args -> {
            var question = """
                    We expect 300 people for the talk about quantum compilers.
                    Is its room big enough, and if not, what do you suggest?""";

            // The knowledge of the agents, read from disk and pasted into their system
            // prompt. Relative to the current directory: run.sh cd's into this directory.
            var documentsDir = Path.of("..", "documents", "agents");
            var sessions = Files.readString(documentsDir.resolve("sessions.md"));
            var rooms = Files.readString(documentsDir.resolve("rooms.md"));

            // One system prompt per agent: the role, the format expected, and the data.
            // The ban on outside knowledge matters — the conference is fictional and the
            // model will happily invent a plausible programme if it is not told to abstain.
            var sessionFinderPrompt = """
                    You are the session finder of a conference programme.
                    Use only the programme below, never your own knowledge.
                    Answer with a single line and nothing else: title | speaker | room | slot

                    PROGRAMME:
                    %s""".formatted(sessions);

            var roomAnalystPrompt = """
                    You are the room analyst of a conference venue.
                    Use only the room list below, never your own knowledge.
                    Answer in one short sentence of plain text, and always give the figures.

                    ROOMS:
                    %s""".formatted(rooms);

            var advisorPrompt = """
                    You are advising the organiser of a conference.
                    Use only the facts given in the message, never your own knowledge.
                    Answer in two or three sentences. If a fact you would need is not in the
                    message, say that it is missing rather than guessing it.""";

            // The supervisor never answers the question: it picks the next agent. The
            // descriptions are what it reads to choose, so they are part of the program.
            // Nothing here asks for JSON: the shape of the answer is the record.
            var supervisorPrompt = """
                    You coordinate a team of agents. You never answer the question
                    yourself, you decide which agent works next and what to ask it.

                    AGENTS:
                    - sessionFinder: finds the session covering a topic, and the room it is held in
                    - roomAnalyst: answers any question about the rooms of the venue and their capacity
                    - advisor: writes the final recommendation, and knows nothing beyond what you give it

                    Call one agent at a time. You may call the same agent again with a different
                    request if an answer raises a new question. Call advisor only once you have
                    gathered every fact the question needs.

                    Answer done, with an empty request, only once advisor has answered.""";

            // A single client serves the supervisor and the three agents: what tells
            // them apart is the system prompt passed on each call.
            var chatClient = builder.build();

            IO.println("===== ❓ QUESTION ❓ =====");
            IO.println(question);
            IO.println();

            // Everything the agents have said so far. This is the only memory of the
            // run: each agent still starts from an empty conversation, only the
            // supervisor sees the whole story.
            var transcript = new StringBuilder("Nothing yet.");
            String answer = null;

            for (int step = 1; step <= MAX_STEPS; step++) {
                // 1) The supervisor decides. It is given the question as it was asked,
                //    never a field extracted from it, plus the transcript.
                var decision = chatClient.prompt()
                        .system(supervisorPrompt)
                        .user("""
                                QUESTION:
                                %s

                                WHAT THE AGENTS HAVE ANSWERED SO FAR:
                                %s""".formatted(question, transcript))
                        // entity() derives the schema from the record and asks for it in the
                        // prompt, but nothing constrains the decoding: this model then leaks
                        // its own channel markup into the answer. json_object is the endpoint
                        // enforcing valid JSON, without the strict schema that would cost the
                        // model its instruction following.
                        .options(OpenAiChatOptions.builder()
                                .responseFormat(ResponseFormat.builder()
                                        .type(ResponseFormat.Type.JSON_OBJECT)
                                        .build()))
                        .call()
                        .entity(Decision.class);

                IO.println("===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====");
                IO.println("step " + step + " of " + MAX_STEPS + " → " + decision.agent());
                IO.println();

                // 2) The dispatch. This switch is all the program decides: which system
                //    prompt goes with the name the model returned. It needs no branch
                //    for a name we do not know, because the schema allows no other.
                var systemPrompt = switch (decision.agent()) {
                    case sessionFinder -> sessionFinderPrompt;
                    case roomAnalyst -> roomAnalystPrompt;
                    case advisor -> advisorPrompt;
                    case done -> null;
                };

                if (systemPrompt == null) {
                    break;
                }

                // 3) The chosen agent runs, and what it said goes back to the supervisor.
                var reply = agent(chatClient, decision.agent().name(), systemPrompt, decision.request());
                IO.println("← " + reply);
                IO.println();

                transcript.append("\n- ").append(decision.agent()).append(" was asked: ").append(decision.request())
                        .append("\n  ").append(decision.agent()).append(" answered: ").append(reply);

                // The advisor concludes, so its answer is the one worth keeping. The
                // supervisor may still send it back for a second pass, and the last
                // one it produces is the answer of the run.
                if (decision.agent() == AgentName.advisor) {
                    answer = reply;
                }
            }

            IO.println("===== 🤖 ANSWER 🤖 =====");
            IO.println(answer != null ? answer
                    : "The supervisor never reached the advisor in " + MAX_STEPS + " steps.");
        };
    }

    // Calls one agent: prints the banner and what it receives, returns its answer so
    // that the caller can add it to the transcript. Nothing is kept between two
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

 - ligne 58 : les noms possibles, dans une `enum`
 - lignes 62 à 65 : la réponse attendue du superviseur, un `record` avec la description de ses champs
 - lignes 112 à 125 : le prompt système du superviseur, sans format JSON : c'est `entity()` qui l'ajoute
 - ligne 129 : un seul `ChatClient` pour le superviseur et les trois agents, seul le prompt système change
 - ligne 141 : la boucle bornée
 - lignes 144 à 162 : le superviseur décide, et `entity(Decision.class)` renvoie directement un `Decision`
 - lignes 157 à 160 : le format `json_object`, qui oblige l'endpoint à renvoyer du JSON valide, sans schéma strict
 - lignes 171 à 176 : le _dispatch_ sur l'`enum`
 - ligne 183 : l'agent choisi reçoit la demande rédigée par le superviseur
 - lignes 193 à 195 : la réponse d'`advisor` est gardée. Le superviseur peut le rappeler pour une seconde passe, c'est alors la dernière réponse qui compte
 - lignes 207 à 216 : l'appel d'un agent, avec `.system()` et `.user()` sur une conversation vide

> ℹ️ Pourquoi `json_object` ? `entity()` seul ajoute le schéma dans le prompt mais ne contraint rien : `gpt-oss-120b` laisse alors passer ses propres balises (`<|start|>assistant<|channel|>final …`) dans la réponse, et Jackson la rejette deux fois sur trois. À l'inverse, un schéma strict, comme avec le SDK OpenAI, lui fait oublier `done`. `json_object` est le juste milieu : du JSON valide garanti, et des consignes toujours suivies.

{|
```text
===== ❓ QUESTION ❓ =====
We expect 300 people for the talk about quantum compilers.
Is its room big enough, and if not, what do you suggest?

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 1 of 8 → sessionFinder

===== 🧩 AGENT sessionFinder 🧩 =====
→ Find the session covering the topic 'quantum compilers' and provide the room it is held in.
← Compiling for the Quantum Edge | Maya Okonkwo | Nautilus | Thursday 14 October, 09:30 – 10:20

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 2 of 8 → roomAnalyst

===== 🧩 AGENT roomAnalyst 🧩 =====
→ What is the capacity of the room Nautilus?
← The Nautilus room has a capacity of 180 seats.

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 3 of 8 → roomAnalyst

===== 🧩 AGENT roomAnalyst 🧩 =====
→ Which rooms at the venue have a capacity of at least 300 seats?
← Coral has a capacity of 420 seats, which is the only room with at least 300 seats.

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 4 of 8 → advisor

===== 🧩 AGENT advisor 🧩 =====
→ We expect 300 people for the talk about quantum compilers. The assigned room (Nautilus) has a capacity of 180, which is insufficient. Recommend moving the session to a suitable room that can accommodate at least 300 attendees, such as the Coral room (capacity 420).
← Since the Nautilus room can only hold 180 people, it won’t accommodate the expected 300 attendees for the quantum compilers talk. Move the session to the Coral room, which has a capacity of 420 and will comfortably meet the attendance requirement.

===== 🧑‍✈️ SUPERVISOR 🧑‍✈️ =====
step 5 of 8 → done

===== 🤖 ANSWER 🤖 =====
Since the Nautilus room can only hold 180 people, it won’t accommodate the expected 300 attendees for the quantum compilers talk. Move the session to the Coral room, which has a capacity of 420 and will comfortably meet the attendance requirement.
```
|}

Pour voir le source complet de cet exemple, c'est [ici](https://github.com/philippart-s/java-ai-area-blog/blob/main/05_spring/_05_09_AgentSupervisor.java) 📜.

#### 📽️ Voyons ça en action !
<video controls class="video-centered">
  <source src="spring-agent-supervisor.mov" type="video/quicktime">
</video>

# 🎯 Le gain par rapport à la version précédente ?

Les six exécutions proposent la salle Coral, là où les six exécutions de la [partie 7](/blog/2026-12-08-java-and-ai-part7) se contentaient d'« une salle plus grande » 🎉.
Aucune ligne de code n'a été ajoutée pour ça : c'est le superviseur qui a décidé, à un moment ou à un autre, de poser à `roomAnalyst` une question que personne n'avait prévue (« quelles salles font au moins 300 places ? » ou « donne-moi toutes les salles »).
Les agents, eux, n'ont pas changé : mêmes prompts, mêmes données.

# ⚖️ Le prix de la liberté

Si vous comparez les six sorties, vous aurez remarqué qu'elles ne se ressemblent pas :
 - 🎲 **pas deux exécutions identiques** : entre 4 et 7 décisions selon les cas, un `advisor` appelé trop tôt, un talk cherché par son titre exact, une vérification de disponibilité dans une seule exécution sur six... Relancez le même exemple, vous obtiendrez un autre chemin. Ce qui était un avantage du workflow, la prévisibilité, a disparu, et avec elle la facilité à tester
 - 💸 **plus d'appels** : chaque agent appelé coûte un appel au superviseur en plus. Là où le workflow faisait trois appels, on en a fait ici entre 8 et 13 selon les exécutions, avec le temps d'exécution et le coût qui vont avec
 - 🛑 **une borne indispensable** : sans `MAX_STEPS` ou `maxAgentsInvocations`, rien n'empêche un superviseur de tourner en rond
 - 📖 **les descriptions font partie du code** : c'est tout ce que le superviseur sait des agents. Décrire `advisor` par ce qu'il ignore (« knows nothing beyond what you give it ») ou écrire la règle d'arrêt comme une condition (« only once advisor has answered ») change plus le comportement du superviseur que n'importe quel réglage de la boucle
 - 🧱 **la forme de la réponse du superviseur compte** : avec `gpt-oss-120b`, un schéma JSON strict garantit la forme mais fait oublier `done` (SDK OpenAI), un schéma seulement décrit dans le prompt laisse passer du texte parasite (Spring AI sans `json_object`), et `json_object` fait les deux. À tester avec votre modèle, ce ne sera pas forcément le même équilibre

> 💡 Workflow ou superviseur ? Si vous savez écrire le chemin à l'avance, écrivez-le : ce sera plus rapide, moins cher et testable. Le superviseur a du sens quand les questions possibles sont trop variées pour être prévues, et que vous acceptez de vérifier ce qu'il produit.

# 🔭 Et après ?

Nos agents sont restés volontairement minimalistes : des données copiées dans leur prompt système, et rien d'autre.
Le cas de la disponibilité de Coral montre leur limite : `sessionFinder` ne sait que trouver un talk, pas dire si une salle est libre.
Avec un outil `findFreeRooms` ([partie 5](/blog/2026-11-16-java-and-ai-part5)), ou un serveur MCP qui expose le planning ([partie 6](/blog/2026-12-02-java-and-ai-part6)), `roomAnalyst` pourrait vérifier l'information au lieu de laisser le superviseur la deviner.
Chaque agent pourrait même boucler sur ses propres outils, avec le pattern [ReAct](/blog/2026-02-22-react-agent).

D'autres pistes, que je n'ai pas abordées ici :
 - les autres patterns décrits par Anthropic : exécution d'agents en parallèle, ou un agent qui évalue et fait corriger le travail d'un autre
 - des agents distants plutôt qu'exécutés dans la même application, avec le protocole [A2A](https://github.com/a2aproject/A2A)

Vous retrouverez les détails sur les superviseurs ici :
- [Building effective agents (Anthropic)](https://www.anthropic.com/engineering/building-effective-agents)
- [LangChain4j](https://docs.langchain4j.dev/tutorials/agents)
- [Quarkus LangChain4j](https://docs.quarkiverse.io/quarkus-langchain4j/dev/agentic.html)
- [Spring AI](https://docs.spring.io/spring-ai/reference/api/effective-agents.html)

# 🏁 Conclusion

Voilà qui clôt ces deux articles sur les agents.
Avec un workflow ([partie 7](/blog/2026-12-08-java-and-ai-part7)), le code décide de tout : c'est prévisible, peu coûteux et facile à tester, mais ça ne fait que ce qu'on a prévu.
Avec un superviseur, le modèle décide de la suite : il peut poser la question que personne n'avait prévue, au prix de plus d'appels, de résultats qui varient d'une exécution à l'autre et d'une boucle qu'il faut borner.
Pas de bon ou de mauvais choix : tout dépend de ce que vous savez prévoir à l'avance 😉.

L'ensemble du code source est disponible dans le dépôt GitHub [java-ai-area-blog](https://github.com/philippart-s/java-ai-area-blog).

Si vous êtes arrivés jusque-là, merci de m'avoir lu et s'il y a des coquilles n'hésitez pas à me faire une [issue ou PR](https://github.com/philippart-s/blog) 😊.
