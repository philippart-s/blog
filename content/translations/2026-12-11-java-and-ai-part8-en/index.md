---
title: "☕️ Java in the AI Era 🤖 - part 8: agents (2/2)"
description: "Choice. The problem is choice. ©Neo"
link: /2026-12-11-java-and-ai-part8-en
image: cover.png
tags:
  - Java
  - AI
  - Code
  - Agents
author: wildagsx
---

🇫🇷 Vous trouverez la version française de cet article [ici]({site.url}2026-12-11-java-and-ai-part8) 🇫🇷.

## TL;DR
> 🧑‍✈️ Eighth article in the series on AI in your Java ☕️ applications, and the second one about **agents**: time for the **supervisor**.  
> 🔀 In [part 7](/blog/2026-12-08-java-and-ai-part7-en), the code decided the order of the agents. Here, one more call to the model, the supervisor, picks the next agent and what to ask it.  
> 🙈 The result: the supervisor can go back to an agent with a new question, and the blind spot from part 7 goes away.  
> ⚖️ The price to pay: runs that don't look alike, more calls to the model, and a loop that needs a limit.  
> ☕️ The same use case is implemented from the lowest level to the highest: Bash, pure Java, the OpenAI SDK, LangChain4j, Quarkus and Spring AI.  
> 🐙 All the examples use OVHcloud [AI Endpoints](https://www.ovhcloud.com/en/public-cloud/ai-endpoints/) and are available [here](https://github.com/philippart-s/java-ai-area-blog).

<br/>

# 📜 Introduction

A quick recap of the previous episodes: this article is part of a series that explains how to integrate AI into the applications we build in Java ☕️.
After the basics ([part 1](/blog/2026-07-21-java-and-ai-part1-en)), memory ([part 2](/blog/2026-08-03-java-and-ai-part2-en) and [part 3](/blog/2026-08-27-java-and-ai-part3-en)), RAG ([part 4](/blog/2026-10-28-java-and-ai-part4-en)), function calling ([part 5](/blog/2026-11-16-java-and-ai-part5-en)), MCP ([part 6](/blog/2026-12-02-java-and-ai-part6-en)) and a first article on agents ([part 7](/blog/2026-12-08-java-and-ai-part7-en)), here is the promised follow-up: the **supervisor** 🧑‍✈️.

In [part 7](/blog/2026-12-08-java-and-ai-part7-en), three agents answered a question from a conference organizer: _we expect 300 people for the talk on quantum compilers, is its room big enough, and if not, what do you suggest?_
The sequence was written in the code: `sessionFinder` found the talk and its room, `roomAnalyst` gave that room's capacity, and `advisor` wrapped it up.
It worked... up to a point: every answer suggested "a bigger room" without ever saying which one, even though the Coral room (420 seats) is free at the same time 🙈.
Nobody had asked `roomAnalyst` for the list of the other rooms, and `advisor` had no way to ask for it.

# 🤷 But why a supervisor?

To fill that blind spot with a workflow, you would have to add a "ask for the rooms that are big enough and free" step.
Then another one for the next case, then yet another... 😩
The code would have to anticipate every question the agents might need to ask each other.

The supervisor flips the idea around: you no longer code the path, you let the model choose it.
This is what Anthropic calls an **agent** in the strict sense in [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents): the model decides what comes next by itself, based on what it has already gathered.
I presented this orchestration mode, with a diagram, in [L'IA et ses agents, comment ça marche ?](/blog/2026-01-22-ai-agents) (in French): now it's time for code, on the six stacks of the series 🤓.

> ⚠️ More freedom also means less control: two runs won't necessarily look alike, each decision costs one more call to the model, and nothing stops a model from never stopping. We'll come back to this at the end of the article.

# 🔎 How does it work?

The three agents from [part 7](/blog/2026-12-08-java-and-ai-part7-en) don't change: same system prompts, same data ([sessions.md](https://github.com/philippart-s/java-ai-area-blog/blob/main/documents/agents/sessions.md) and [rooms.md](https://github.com/philippart-s/java-ai-area-blog/blob/main/documents/agents/rooms.md)), and still a conversation that starts from scratch on every call.
What changes is what calls them: a loop, driven by a fourth call to the model, the **supervisor**.

On each turn of the loop:
 1. 🧑‍✈️ the supervisor receives the question, exactly as it was asked, and everything the agents have answered so far
 2. 📝 it answers with a JSON object: the agent to call and what to ask it, for example `\{"agent": "roomAnalyst", "request": "Which rooms can seat 300 people?"\}`
 3. 🔀 the code calls the chosen agent with that request, and adds its answer to the transcript
 4. 🔁 and again, until the supervisor answers `done`

Three differences with the workflow from [part 7](/blog/2026-12-08-java-and-ai-part7-en):
 - 🙅 the code no longer extracts anything from the question (the topic, the number of people): the supervisor reads it and writes each agent's request
 - 📖 each agent's **description** is no longer decorative: it's what the supervisor reads to choose. So it is part of the program, just like the code
 - 🛑 the loop is **bounded**, to 8 agent calls: a model that decides what comes next can also decide never to stop

Only the supervisor sees the whole story: the agents only receive the request it wrote for them.

# 🖥️ The basics: Bash

As usual, we start with `curl` and `jq`.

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

 - lines 26 and 27: the question, the same as in [part 7](/blog/2026-12-08-java-and-ai-part7-en)
 - line 31: the maximum number of agent calls
 - lines 41 to 58: the system prompts of the three agents, identical to those in [part 7](/blog/2026-12-08-java-and-ai-part7-en)
 - lines 62 to 76: the supervisor's system prompt. It never answers the question, it picks who does the work
 - lines 66 to 68: the description of the agents, the only thing the supervisor knows about them. Stating that `advisor` knows nothing beyond what it is given nudges the supervisor to pass it all the facts
 - lines 70 to 72: the rules: one agent at a time, the right to call an agent again with another request, and `advisor` only once all the facts are gathered
 - lines 74 to 76: the answer format, a one-line JSON object, and `done` once `advisor` has answered
 - line 110: the run's transcript, the loop's only memory
 - line 113: the loop, bounded by `MAX_STEPS`
 - lines 116 to 120: the supervisor receives the full question and the transcript
 - lines 123 to 125: we keep the JSON object (the model likes to wrap it in a Markdown block) and extract the agent's name and the request
 - lines 133 to 142: the _dispatch_: that's all the script still decides, which system prompt goes with the name returned by the model. `done` stops the loop, and so does an unknown name
 - line 145: the chosen agent receives the request written by the supervisor
 - lines 149 to 151: the request and the answer are added to the transcript
 - lines 154 to 156: `advisor`'s answer is the one we keep
 - line 160: the final answer, or a message if the supervisor never made it to `advisor`

And here is the result:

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

This run shows the supervisor's freedom (and its hesitations 😅) quite well:
 - it starts by calling `advisor`, even though the instructions tell it to wait until it has all the facts. `advisor` honestly answers that it is missing information
 - it then looks for the "quantum compilers" talk as an exact title, doesn't find it, and rephrases its request
 - it asks `roomAnalyst` for Nautilus' capacity **and** the list of all the rooms: the question nobody had asked in [part 7](/blog/2026-12-08-java-and-ai-part7-en) 🎉
 - `advisor` finally gets all the facts, and suggests the Coral room

Six agent calls instead of three, and a path nobody wrote.

To see the full source code of this example, it's [here](https://github.com/philippart-s/java-ai-area-blog/blob/main/00_bash/00.08_AgentSupervisor.sh) 📜.

#### 📽️ Let's see it in action!
<video controls class="video-centered">
  <source src="bash-agent-supervisor.mov" type="video/quicktime">
</video>

# ☕️ Java

## ✍️ Pure Java

The library-free Java version follows exactly the same pattern, with the JDK `HttpClient` and Jackson.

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

 - line 37: the maximum number of agent calls
 - lines 56 to 76: the system prompts of the three agents, unchanged
 - lines 80 to 95: the supervisor's system prompt, with the description of the agents, the rules and the expected JSON format
 - line 104: the run's transcript
 - line 107: the bounded loop
 - lines 110 to 115: the supervisor receives the full question and the transcript
 - lines 117 to 119: the decision, read with Jackson
 - lines 125 to 127: `done` stops the loop
 - lines 131 to 141: the _dispatch_, with a `switch` on the name returned by the model. An unknown name stops the loop
 - line 144: the chosen agent receives the request written by the supervisor
 - lines 148 and 149: the request and the answer are added to the transcript
 - lines 166 to 173: we only keep what sits between the first and the last curly brace, to get rid of a possible Markdown block around the JSON
 - lines 186 to 198: the call to the model, with an empty conversation every time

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

This time, the supervisor takes a more direct path to the Coral room.

To see the full source code of this example, it's [here](https://github.com/philippart-s/java-ai-area-blog/blob/main/01_pure_java/_01_09_AgentSupervisor.java) 📜.

#### 📽️ Let's see it in action!
<video controls class="video-centered">
  <source src="java-agent-supervisor.mov" type="video/quicktime">
</video>

## 🛠️ With the OpenAI SDK

As in [part 7](/blog/2026-12-08-java-and-ai-part7-en), the OpenAI SDK has no agent concept usable with AI Endpoints, so we write the loop ourselves.
On the other hand, it brings something very handy for the supervisor: **structured outputs**.
Rather than asking for JSON in the prompt and parsing it by hand, we describe the expected answer with a `record`, and the SDK takes care of the rest.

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

 - line 47: the possible names, in an `enum`: in the JSON schema, they become a closed list, no other value can come back
 - lines 51 to 53: the supervisor's expected answer, a `record`. The field descriptions travel with the schema, and the model reads them
 - lines 94 to 107: the supervisor's system prompt, which no longer mentions JSON: the shape of the answer is the `record`
 - lines 122 to 127: the supervisor decides, and we get a `Decision` back directly
 - lines 136 to 141: the `switch` is on the `enum`: no need for an unknown-name case, the schema doesn't allow any
 - lines 159 to 162: the loop stops as soon as `advisor` has answered
 - lines 173 to 184: `responseFormat(Decision.class)` turns the `record` into a strict JSON schema, enforced by the endpoint, and the SDK returns the filled `record`

> ⚠️ Why stop on `advisor` rather than wait for `done`? Because with a strict schema, `gpt-oss-120b` follows the prompt's instructions much less closely: the shape of the answer is guaranteed, but it never returns `done` and keeps naming agents. So the code doesn't rely on it.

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

The loop stops as soon as `advisor` has answered, without waiting for a `done` (which would never have come anyway).

To see the full source code of this example, it's [here](https://github.com/philippart-s/java-ai-area-blog/blob/main/02_sdk_java/_02_09_AgentSupervisor.java) 📜.

#### 📽️ Let's see it in action!
<video controls class="video-centered">
  <source src="java-sdk-agent-supervisor.mov" type="video/quicktime">
</video>

## 🦜 With LangChain4j

With LangChain4j, no more loop to write: the [langchain4j-agentic](https://docs.langchain4j.dev/tutorials/agents) module provides a `supervisorBuilder()`.
It adds a **planner**, a call to the model before each agent, which picks the next agent and the arguments to pass to it.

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

 - line 42: the maximum number of agent calls
 - lines 54 to 76: the three agents. Unlike in [part 7](/blog/2026-12-08-java-and-ai-part7-en), each one takes a single free-text argument (`topic`, `roomQuestion`, `brief`), because the planner writes it: no agent reads what another one produced
 - lines 57, 65 and 73: each agent's description, and the name of its argument, are what the planner sees to choose
 - line 101: one call to the planner before each agent: we go way past the default one-minute timeout
 - lines 109 to 125: the _listener_. The planner's decision is not an event of its own, but the agent about to be called and its arguments are exactly what was decided: so the supervisor banner is printed in `beforeAgentInvocation` (lines 111 to 118)
 - lines 130 to 162: the creation of the three agents, with their system prompts and their data, as in [part 7](/blog/2026-12-08-java-and-ai-part7-en)
 - lines 166 to 171: the supervisor: the agents it can call and the limit (`maxAgentsInvocations`). Nothing says in which order, nor how many times
 - line 179: the supervisor receives the full question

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

Two calls to sessionFinder when one would have been enough 🤷‍♂️.
The arguments printed are the ones the planner wrote itself: `topic`, `roomQuestion` and `brief`.

To see the full source code of this example, it's [here](https://github.com/philippart-s/java-ai-area-blog/blob/main/03_langchain4j/_03_10_AgentSupervisor.java) 📜.

#### 📽️ Let's see it in action!
<video controls class="video-centered">
  <source src="langchain4j-agent-supervisor.mov" type="video/quicktime">
</video>

## ⚡️ With Quarkus

With Quarkus, the `@SequenceAgent` sequence from [part 7](/blog/2026-12-08-java-and-ai-part7-en) becomes a `@SupervisorAgent`.
This time, a dedicated configuration file is needed, `supervisor.properties`, mounted as `application.properties` by JBang:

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

 - line 13: the planner picks an agent and writes its arguments in a single structured answer, which goes way past the default 10-second timeout
 - lines 18 and 19: the planner remembers the whole run thanks to its chat memory, one exchange per agent called: the window must be wider than the limit on the number of calls

And the code:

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

 - line 26: `supervisor.properties` is mounted as `application.properties`
 - line 53: the maximum number of agent calls
 - lines 64 to 87: the two Markdown files, exposed by a CDI bean named `documents`.
 - lines 101 and 116: the system prompts read the files with `\{cdi:documents.sessions\}` and `\{cdi:documents.rooms\}`, a Qute expression that calls the bean
 - lines 94 to 135: the three agents, with a single free-text argument, written by the planner, and a description it reads to choose
 - lines 140 to 145: the supervisor, declared with `@SupervisorAgent`, the list of agents and the limit. The planner reads the question under the `request` key (line 144)
 - lines 152 to 181: the listener, a CDI bean picked up by the extension, which prints the supervisor's decision right before the agent. Since the supervisor is itself an agent, we skip it by its name
 - line 200: the supervisor receives the full question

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

Two different questions to `roomAnalyst`, then `advisor` with all the facts.

To see the full source code of this example, it's [here](https://github.com/philippart-s/java-ai-area-blog/blob/main/04_quarkus/_04_09_AgentSupervisor.java) 📜.

#### 📽️ Let's see it in action!
<video controls class="video-centered">
  <source src="quarkus-agent-supervisor.mov" type="video/quicktime">
</video>

## ☘️ With Spring AI

Spring AI still has no module dedicated to agents: its [Building Effective Agents](https://docs.spring.io/spring-ai/reference/api/effective-agents.html) page writes these patterns with the regular `ChatClient`.
So we write the loop by hand, as in pure Java, but taking advantage of converting the answer into a `record` with `entity()`.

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

 - line 58: the possible names, in an `enum`
 - lines 62 to 65: the supervisor's expected answer, a `record` with the description of its fields
 - lines 112 to 125: the supervisor's system prompt, without a JSON format: `entity()` adds it
 - line 129: a single `ChatClient` for the supervisor and the three agents, only the system prompt changes
 - line 141: the bounded loop
 - lines 144 to 162: the supervisor decides, and `entity(Decision.class)` returns a `Decision` directly
 - lines 157 to 160: the `json_object` format, which forces the endpoint to return valid JSON, without a strict schema
 - lines 171 to 176: the _dispatch_ on the `enum`
 - line 183: the chosen agent receives the request written by the supervisor
 - lines 193 to 195: `advisor`'s answer is kept. The supervisor can call it again for a second pass, in which case the last answer wins
 - lines 207 to 216: calling an agent, with `.system()` and `.user()` on an empty conversation

> ℹ️ Why `json_object`? `entity()` alone adds the schema to the prompt but doesn't enforce anything: `gpt-oss-120b` then lets its own tags (`<|start|>assistant<|channel|>final …`) slip into the answer, and Jackson rejects it two times out of three. Conversely, a strict schema, as with the OpenAI SDK, makes it forget `done`. `json_object` is the sweet spot: guaranteed valid JSON, and instructions still followed.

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

To see the full source code of this example, it's [here](https://github.com/philippart-s/java-ai-area-blog/blob/main/05_spring/_05_09_AgentSupervisor.java) 📜.

#### 📽️ Let's see it in action!
<video controls class="video-centered">
  <source src="spring-agent-supervisor.mov" type="video/quicktime">
</video>

# 🎯 What did we gain over the previous version?

All six runs suggest the Coral room, where the six runs of [part 7](/blog/2026-12-08-java-and-ai-part7-en) settled for "a bigger room" 🎉.
Not a single line of code was added for that: at some point, the supervisor decided to ask `roomAnalyst` a question nobody had planned for ("which rooms have at least 300 seats?" or "give me all the rooms").
The agents themselves didn't change: same prompts, same data.

# ⚖️ The price of freedom

If you compare the six outputs, you will have noticed that they don't look alike:
 - 🎲 **no two identical runs**: between 4 and 7 decisions depending on the case, an `advisor` called too early, a talk searched by its exact title, an availability check in only one run out of six... Run the same example again and you'll get another path. What was an advantage of the workflow, predictability, is gone, and with it the ease of testing
 - 💸 **more calls**: each agent call costs one extra call to the supervisor. Where the workflow made three calls, here we made between 8 and 13 depending on the run, with the execution time and cost that come with it
 - 🛑 **a limit is a must**: without `MAX_STEPS` or `maxAgentsInvocations`, nothing stops a supervisor from going round in circles
 - 📖 **descriptions are part of the code**: they are all the supervisor knows about the agents. Describing `advisor` by what it doesn't know ("knows nothing beyond what you give it") or writing the stop rule as a condition ("only once advisor has answered") changes the supervisor's behavior more than any loop setting
 - 🧱 **the shape of the supervisor's answer matters**: with `gpt-oss-120b`, a strict JSON schema guarantees the shape but makes it forget `done` (OpenAI SDK), a schema only described in the prompt lets stray text through (Spring AI without `json_object`), and `json_object` does both. Test it with your own model, the balance may well be different

> 💡 Workflow or supervisor? If you can write the path in advance, write it: it will be faster, cheaper and testable. A supervisor makes sense when the possible questions are too varied to be anticipated, and you're willing to check what it produces.

# 🔭 What's next?

Our agents were deliberately kept minimal: data copied into their system prompt, and nothing else.
Coral's availability shows their limit: `sessionFinder` can only find a talk, not tell whether a room is free.
With a `findFreeRooms` tool ([part 5](/blog/2026-11-16-java-and-ai-part5-en)), or an MCP server exposing the schedule ([part 6](/blog/2026-12-02-java-and-ai-part6-en)), `roomAnalyst` could check the information instead of leaving the supervisor to guess it.
Each agent could even loop over its own tools, with the [ReAct](/blog/2026-02-22-react-agent-en) pattern.

Other leads I haven't covered here:
 - the other patterns described by Anthropic: running agents in parallel, or an agent that evaluates another one's work and has it corrected
 - remote agents rather than ones running in the same application, with the [A2A](https://github.com/a2aproject/A2A) protocol

You'll find more details on supervisors here:
- [Building effective agents (Anthropic)](https://www.anthropic.com/engineering/building-effective-agents)
- [LangChain4j](https://docs.langchain4j.dev/tutorials/agents)
- [Quarkus LangChain4j](https://docs.quarkiverse.io/quarkus-langchain4j/dev/agentic.html)
- [Spring AI](https://docs.spring.io/spring-ai/reference/api/effective-agents.html)

# 🏁 Conclusion

That wraps up these two articles on agents.
With a workflow ([part 7](/blog/2026-12-08-java-and-ai-part7-en)), the code decides everything: it's predictable, cheap and easy to test, but it only does what you planned.
With a supervisor, the model decides what comes next: it can ask the question nobody had planned for, at the cost of more calls, results that vary from one run to the next, and a loop that needs a limit.
There's no right or wrong choice: it all depends on what you can anticipate 😉.

The full source code is available in the GitHub repository [java-ai-area-blog](https://github.com/philippart-s/java-ai-area-blog).

If you made it this far, thanks for reading! If you spot any typos, feel free to open an [issue or PR](https://github.com/philippart-s/blog) 😊.

