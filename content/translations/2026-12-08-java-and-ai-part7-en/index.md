---
title: "☕️ Java in the AI Era 🤖 - part 7: agents (1/2)"
description: "Never send a human to do a machine's job. ©Agent Smith"
link: /2026-12-08-java-and-ai-part7-en
image: cover.png
tags:
  - Java
  - AI
  - Code
  - Agents
author: wildagsx
---

🇫🇷 Vous trouverez la version française de cet article [ici]({site.url}2026-12-08-java-and-ai-part7) 🇫🇷.

## TL;DR
> 🧩 Seventh article of the series about AI in your Java applications ☕️, and the first of two dedicated to **agents**.  
> 🤷 Rather than one prompt that does everything, the work is split between several specialised agents: each one with its own role, data and answer format.  
> 🧠 The principle: in its simplest form, an agent is a system prompt of its own and a separate call to the model. Here, **the code** decides the order of the agents and what each one receives: it's a _workflow_.  
> 🙈 What is predictable is predictable all the way down to its mistakes: the last agent doesn't know the list of rooms, so it can't suggest another one.  
> ☕️ The same use case is implemented from the lowest level to the highest: Bash, pure Java, the OpenAI SDK, LangChain4j, Quarkus and Spring AI.  
> 🐙 All the examples use OVHcloud [AI Endpoints](https://www.ovhcloud.com/en/public-cloud/ai-endpoints/) and are available [here](https://github.com/philippart-s/java-ai-area-blog).

<br/>

# 📜 Introduction

A quick reminder of the previous episodes: this article is part of a series that explains how to integrate AI into the applications we develop in Java ☕️.
After the basics ([part 1](/blog/2026-07-21-java-and-ai-part1-en)), memory ([part 2](/blog/2026-08-03-java-and-ai-part2-en) and [part 3](/blog/2026-08-27-java-and-ai-part3-en)), RAG ([part 4](/blog/2026-10-28-java-and-ai-part4-en)), function calling ([part 5](/blog/2026-11-16-java-and-ai-part5-en)) and MCP ([part 6](/blog/2026-12-02-java-and-ai-part6-en)), let's tackle the trendy topic: **agents** 🤖.

The topic being a big one, it will be covered in two articles:
 - in this one, the chaining of the agents is written in the code: it's a **workflow**
 - in the next one, a **supervisor** agent will decide by itself which agent to call, and with what

# 🤷 But why agents?

So far, our chatbot had only one system prompt (`provide a concise answer`), and that's the one we asked every question to.
It works as long as the question is simple, but let's imagine this one, asked by a conference organiser: _we expect 300 people for the talk about quantum compilers, is its room big enough, and if not, what do you suggest?_

To answer it, you have to:
 1. find the talk in the programme, and its room
 2. find the capacity of this room in the list of rooms
 3. compare it with the expected attendance, and suggest a solution

We could put everything in a single prompt: the programme, the rooms and the question.
But the more you ask of a single prompt, the harder it is to evolve it, to understand where it goes wrong and to test it.
It's the same logic as for our code: we prefer classes that do one thing, and do it well 😉.

So the idea is to split the work between several specialised **agents**, each one with its own role, data and answer format.

> ℹ️ The word _agent_ is used for just about everything these days 😅. In this article, I use the distinction made by Anthropic in [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents): in a **workflow**, the code orchestrates the calls to the model along a path written in advance; in an **agent** in the strict sense, the model decides what comes next. This article covers the first case, the simplest chaining, called _prompt chaining_.

# 🔎 How does it work?

First thing to understand: **in its simplest form, an agent is a system prompt of its own and a separate call to the model** ⚠️.
No magic, no new API on the model side: each agent is a call to `/chat/completions` like the ones we've been making since [part 1](/blog/2026-07-21-java-and-ai-part1-en), with a conversation that starts from scratch.

Simplest form, because in practice an agent embeds everything we've seen in this series, in the service of its own task:
 - 🧠 memory ([part 2](/blog/2026-08-03-java-and-ai-part2-en) and [part 3](/blog/2026-08-27-java-and-ai-part3-en))
 - 📜 data, brought in by RAG ([part 4](/blog/2026-10-28-java-and-ai-part4-en))
 - 🛠️ tools, local with function calling ([part 5](/blog/2026-11-16-java-and-ai-part5-en)) or remote with MCP ([part 6](/blog/2026-12-02-java-and-ai-part6-en))

It can even loop over its tools until it considers it has its answer: that's the ReAct pattern.
If you want to dig deeper, I detailed my definition of an agent and the different ways to orchestrate them in [L'IA et ses agents, comment ça marche ?](/blog/2026-01-22-ai-agents) (in French), and the ReAct loop in [Teaching your agent to think with the ReAct pattern](/blog/2026-02-22-react-agent-en) 🤓.
In this article, the agents are deliberately kept minimal, to focus on one thing only: how they are chained.

For our question, we have three agents:
 - 🔎 `sessionFinder`: it knows the conference programme, and answers with one line in the format `title | speaker | room | slot`
 - 📐 `roomAnalyst`: it knows the list of rooms, and answers with the capacity of the one it's asked about
 - 💡 `advisor`: it knows nothing, it receives the answers of the two others and the expected attendance, and concludes

It's our code that calls them, one after the other, and decides what each one receives: the answer of the first one is used to build the question of the second one, and both answers are used to build the question of the third one.
The model never chooses what comes next.

## 🌊 The data

For the example, we use the programme of an imaginary conference, DevFest Atlantide 2027, described in two Markdown files: [sessions.md](https://github.com/philippart-s/java-ai-area-blog/blob/main/documents/agents/sessions.md) and [rooms.md](https://github.com/philippart-s/java-ai-area-blog/blob/main/documents/agents/rooms.md).
They are small enough to be pasted whole into the system prompt of the agents.
It's a choice to keep the example readable, not a rule: nothing would prevent `sessionFinder` from querying a vector store ([part 4](/blog/2026-10-28-java-and-ai-part4-en)), or `roomAnalyst` from calling a `findFreeRooms` tool ([part 5](/blog/2026-11-16-java-and-ai-part5-en)) or an MCP server ([part 6](/blog/2026-12-02-java-and-ai-part6-en)).

Here are the rooms:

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

And the talk we're interested in, in the programme:

{|
```markdown
## Compiling for the Quantum Edge

- Speaker: Maya Okonkwo
- Room: Nautilus
- Slot: Thursday 14 October, 09:30 – 10:20
```
|}

As you may have noticed, the Nautilus room only has 180 seats, but the Coral room has 420 😉.

> ⚠️ The conference being imaginary, each system prompt forbids the model to use its own knowledge. Without this instruction, it happily invents a perfectly plausible programme.

# 🖥️ The basics: Bash

As in the previous articles, let's start with `curl` and `jq`, to clearly see that our agents are nothing but calls to the model.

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

 - lines 25 and 26: the question asked
 - lines 30 and 31: what the code extracts from the question for the first agent. It's done by hand, on purpose: in this script, nothing is decided at runtime
 - lines 34 to 36: reading the two Markdown files
 - lines 41 to 46: the system prompt of `sessionFinder`, with the programme. The format, one line separated by `|`, is enforced: the script will have to read this answer, not just display it
 - lines 48 to 53: the system prompt of `roomAnalyst`, with the list of rooms
 - lines 55 to 58: the system prompt of `advisor`, which has no data and must say when a piece of information is missing rather than invent it
 - lines 61 to 72: the call to the model, with a system message and a user message. Nothing is kept from one call to the next: each agent starts from an empty conversation
 - lines 76 to 83: calling an agent. The banner goes to the error output and the answer to the standard output, so that it can be captured in a variable
 - line 92: the first agent receives the topic of the talk
 - line 98: the handoff: the answer of the first agent is cut to extract the room (the third field)
 - line 99: the second agent receives a question built with this room
 - lines 105 to 109: the message of the third agent, built with the two previous answers and the expected attendance
 - line 111: the third agent

And here is the result:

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

Each agent does its job: the first one finds the talk and its room, the second one the capacity of the room, and the third one concludes that 180 seats are not enough for 300 people 🎉.
However, it only suggests "a larger room" without saying which one: we'll come back to that 😉.

To see the full source code of this example, it's [here](https://github.com/philippart-s/java-ai-area-blog/blob/main/00_bash/00.07_AgentWorkflow.sh) 📜.

#### 📽️ Let's see it in action!
<video controls class="video-centered">
  <source src="bash-agent-workflow.mov" type="video/quicktime">
</video>

# ☕️ Java

## ✍️ Pure Java

Let's move on to the Java version without any library, with the JDK `HttpClient` and Jackson.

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

 - lines 44 and 45: the topic and the expected attendance, extracted by hand from the question
 - lines 49 to 51: reading the two Markdown files
 - lines 56 to 76: the system prompts of the three agents, with their data
 - line 85: the first agent receives the topic of the talk
 - line 91: the handoff: the line returned by the first agent is cut to extract the room
 - line 92: the second agent receives a question built with this room
 - lines 99 to 105: the message of the third agent, built with the two previous answers
 - line 107: the third agent
 - lines 116 to 121: calling an agent: the banner, what it receives, and its answer
 - lines 125 to 137: the request sent to the model, with a list of messages created on each call: each agent starts from an empty conversation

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

To see the full source code of this example, it's [here](https://github.com/philippart-s/java-ai-area-blog/blob/main/01_pure_java/_01_08_AgentWorkflow.java) 📜.

#### 📽️ Let's see it in action!
<video controls class="video-centered">
  <source src="java-agent-workflow.mov" type="video/quicktime">
</video>

## 🛠️ With the OpenAI SDK

The OpenAI SDK has no agent concept usable with AI Endpoints.
It does contain `beta/agents` classes, but they call the `/v1/agents` and `/v1/responses` APIs, specific to OpenAI, which AI Endpoints doesn't offer.
So we chain the calls ourselves, as in pure Java, the SDK taking care of building the requests.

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

 - lines 27 to 31: the OpenAI client, pointed at AI Endpoints
 - line 83: the first agent receives the topic of the talk
 - line 89: the handoff, by cutting the line returned by the first agent
 - line 90: the second agent
 - lines 97 to 103: the message of the third agent
 - line 105: the third agent
 - lines 123 to 133: one set of parameters per call, with the system message of the agent and the user message. Here again, nothing is kept from one agent to the next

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

To see the full source code of this example, it's [here](https://github.com/philippart-s/java-ai-area-blog/blob/main/02_sdk_java/_02_08_AgentWorkflow.java) 📜.

#### 📽️ Let's see it in action!
<video controls class="video-centered">
  <source src="java-sdk-agent-workflow.mov" type="video/quicktime">
</video>

## 🦜 With LangChain4j

With LangChain4j, we move up a gear: the library offers a dedicated module, [langchain4j-agentic](https://docs.langchain4j.dev/tutorials/agents).
An agent is declared there like an AI Service: an interface, whose method is annotated with `@Agent`.
Each agent writes its answer in a shared space, the _agentic scope_, under a name (`outputKey`) that the following agents can read.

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

 - lines 40 and 41: the interfaces must be public, because the framework calls their methods by reflection. A _package-private_ interface causes an `IllegalAccessException` at runtime
 - lines 42 to 46: the first agent. Its user message is the topic (`\{\{topic\}\}`), and it writes its answer in the shared space under the name `session`
 - lines 48 to 54: the second agent reads `\{\{session\}\}`, the answer of the first one, and writes its own under the name `roomFacts`
 - lines 56 to 65: the third agent reads the two previous answers and the expected attendance
 - line 94: three successive calls to the model go well beyond LangChain4j's default one-minute timeout
 - lines 102 to 114: a _listener_ that displays what each agent receives and returns
 - lines 119 to 151: the creation of the three agents, each one with its system prompt and its data
 - lines 156 to 159: the sequence: the three agents in their execution order, and the name of the value to return
 - line 166: running the workflow, with the two initial values of the shared space

The handoff has changed: no need to cut the answer of the first agent anymore, the second one receives it whole and it's up to the model to find the room in it.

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

The inputs of each agent are now named, they come straight from the shared space.

To see the full source code of this example, it's [here](https://github.com/philippart-s/java-ai-area-blog/blob/main/03_langchain4j/_03_09_AgentWorkflow.java) 📜.

#### 📽️ Let's see it in action!
<video controls class="video-centered">
  <source src="langchain4j-agent-workflow.mov" type="video/quicktime">
</video>

## ⚡️ With Quarkus

Quarkus relies on the LangChain4j agentic module with the `quarkus-langchain4j-agentic` extension and, true to its habits, replaces the _builders_ with annotations.
Nothing to add in the `application.properties` file, the one from the previous examples is enough.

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

 - line 7: the `quarkus-langchain4j-agentic` extension
 - lines 58 to 69: the first agent, with its system prompt in `@SystemMessage`. Quarkus templates use Qute, with single braces (`\{topic\}`)
 - lines 64, 65 and 68: the programme is injected into the prompt with `\{sessions\}`, a value of the shared space like any other, declared as a parameter of the agent with `@V("sessions")`
 - lines 71 to 100: the second and third agents, which read the previous answers in the shared space
 - lines 105 to 110: the sequence, declared with `@SequenceAgent` and the list of agents in their execution order. Its parameters (lines 108 and 109) are the initial values of the shared space: the topic, the expected attendance and the content of the two files
 - lines 115 to 144: the listener, a simple CDI bean that the extension detects on its own
 - lines 146 and 147: injecting the sequence, like any AI Service
 - lines 164 to 166: reading the two Markdown files
 - line 173: running the workflow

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

To see the full source code of this example, it's [here](https://github.com/philippart-s/java-ai-area-blog/blob/main/04_quarkus/_04_08_AgentWorkflow.java) 📜.

#### 📽️ Let's see it in action!
<video controls class="video-centered">
  <source src="quarkus-agent-workflow.mov" type="video/quicktime">
</video>

## ☘️ With Spring AI

Spring AI doesn't have a module dedicated to agents (yet), for now only a documentation page describes how to do it programmatically: [Building Effective Agents](https://docs.spring.io/spring-ai/reference/api/effective-agents.html).
So we end up with code very close to the pure Java version.

> ⚠️ There is a project in incubation, [spring-ai-agent](https://github.com/spring-projects-experimental/spring-ai-agent), planned with the Spring AI 3.0 release in May 2027.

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

 - lines 72 to 92: the system prompts of the three agents, with their data
 - line 96: a single `ChatClient` for the three agents: what tells them apart is the system prompt passed on each call
 - line 105: the first agent receives the topic of the talk
 - line 111: the handoff, by cutting the line returned by the first agent
 - lines 112 and 113: the second agent
 - lines 120 to 126: the message of the third agent
 - line 128: the third agent
 - lines 139 to 148: calling an agent, with `.system()` and `.user()` on an empty conversation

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

To see the full source code of this example, it's [here](https://github.com/philippart-s/java-ai-area-blog/blob/main/05_spring/_05_08_AgentWorkflow.java) 📜.

#### 📽️ Let's see it in action!
<video controls class="video-centered">
  <source src="spring-agent-workflow.mov" type="video/quicktime">
</video>

# 🙈 The workflow's blind spot

If you read the answers carefully, they all look alike: move the talk to a larger room, split it into two slots, or add an overflow room with a live stream.
None of them says **which** room 🤔.

And yet, with the two files in front of you, the answer is obvious: the Coral room has 420 seats, and it's free on Thursday at 9:30.

It's not the model that gets it wrong, it's our workflow that didn't give it the information:
 - `roomAnalyst` knows all the rooms, but we only asked it for the capacity of the Nautilus room
 - `advisor` only receives the two previous answers, and has no way to ask for anything else

The path is written in the code, so it's perfectly **predictable**: same chaining, same calls, and the same answer, give or take the wording, whatever the stack 🎯.
But it's predictable all the way down to its blind spots: if the question wasn't anticipated by the developer, no agent will ask it.

> ℹ️ We could of course add a step that asks `roomAnalyst` for the list of rooms that are big enough. But once again, it would be up to the code to anticipate the question, and we'd have to start over for every new case.

# 🔭 What's next?

The logical next step is to let the model decide the chaining: a **supervisor** agent that receives the question, chooses which agent to call, with which request, and starts over as long as a piece of information is missing.
That will be the topic of the second part dedicated to agents 😉.
And if, on top of that, the agents have tools at their disposal, the supervisor can fetch the missing information by itself, without the code having anticipated it.

_Prompt chaining_ is not the only possible workflow, the Anthropic article describes others: routing to an agent depending on the question, running several agents in parallel, or an agent that evaluates the work of another one and has it corrected.
LangChain4j and Quarkus actually offer equivalents to `sequenceBuilder()` / `@SequenceAgent` for these cases: parallel, conditional or looping agents.

You'll find the details about agents here:
- [Building effective agents (Anthropic)](https://www.anthropic.com/engineering/building-effective-agents)
- [LangChain4j](https://docs.langchain4j.dev/tutorials/agents)
- [Quarkus LangChain4j](https://docs.quarkiverse.io/quarkus-langchain4j/dev/agentic.html)
- [Spring AI](https://docs.spring.io/spring-ai/reference/api/effective-agents.html)

# 🏁 Conclusion

That's it for this first part about agents.
Behind the word, we find calls to the model that we've known since [part 1](/blog/2026-07-21-java-and-ai-part1-en), each one with its system prompt, its data and its answer format.
By chaining these calls in the code, we get a simple, predictable and easy-to-test workflow... but one that will only ever do what it was planned to do.

The full source code is available in the GitHub repository [java-ai-area-blog](https://github.com/philippart-s/java-ai-area-blog).

If you made it this far, thanks for reading! If you spot any typos, feel free to open an [issue or PR](https://github.com/philippart-s/blog) 😊.
