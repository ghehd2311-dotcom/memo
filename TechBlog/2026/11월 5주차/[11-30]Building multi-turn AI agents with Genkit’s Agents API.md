
    # Building multi-turn AI agents with Genkit’s Agents API

    링크:
    https://blog.logrocket.com/building-multi-turn-ai-agents-genkits-agents-api/

    ## AI 요약

    # Genkit Agents API를 활용한 안정적인 AI 에이전트 구축 가이드

전통적인 요청-응답(Request-Response) 모델 기반의 AI 에이전트는 클라이언트 연결이 끊기면 작업이 중단되는 한계가 있었습니다. 이를 해결하기 위해 개발자는 별도의 작업 큐, 워커, 지속성 레이어 등을 직접 구축해야 했습니다. 

Firebase 팀이 공개한 **Genkit Agents API**는 이러한 인프라 구축 부담을 프레임워크 내부로 흡수하여, 장기 실행 작업과 세션 관리 기능을 제공합니다.

---

## 1. 프로젝트 초기화 및 환경 설정

Node.js 환경에서 Genkit 프로젝트를 시작하기 위해 필요한 패키지를 설치합니다.

```bash
mkdir genkit-agents && cd genkit-agents
pnpm init
pnpm add genkit @genkit-ai/google-genai @genkit-ai/express
pnpm add -D typescript tsx @types/node
```

Gemini API 키를 환경 변수로 설정한 후, Genkit 인스턴스를 초기화합니다.

```typescript
// src/genkit.ts
import { genkit } from "genkit/beta";
import { googleAI } from "@genkit-ai/google-genai";

export const ai = genkit({
  plugins: [googleAI()],
});
```

---

## 2. 에이전트 정의 및 대화 관리

`ai.defineAgent`를 사용하여 모델과 시스템 지시사항이 포함된 에이전트를 등록합니다.

```typescript
// src/assistant.ts
import { ai } from "./genkit";
import { googleAI } from "@genkit-ai/google-genai";

export const assistant = ai.defineAgent({
  name: "assistant",
  system: "You are a concise, helpful assistant. Answer in one or two sentences.",
  model: googleAI.model("gemini-flash-latest"),
});
```

`chat()`을 호출하여 세션을 열고 대화를 진행할 수 있습니다. 단건 전송(`send`)과 스트리밍 전송(`sendStream`)을 지원합니다.

```typescript
import { assistant } from "./src/assistant";

const chat = assistant.chat();
const res = await chat.send("My name is Ada. Remember it.");
console.log(res.text);
```

---

## 3. 세션 지속성 (Firestore 연동)

프로세스 종료 시 사라지는 인메모리 세션의 한계를 극복하기 위해 **FirestoreSessionStore**를 적용합니다. 이를 통해 클라이언트는 **세션 ID(Session ID)**만으로 이전 대화 상태에 다시 연결할 수 있습니다.

```typescript
// src/assistant.ts
import { ai } from "./genkit";
import { googleAI } from "@genkit-ai/google-genai";
import { FirestoreSessionStore } from "@genkit-ai/google-cloud/beta";

export const assistant = ai.defineAgent({
  name: "assistant",
  system: "You are a concise, helpful assistant.",
  model: googleAI.model("gemini-flash-latest"),
  store: new FirestoreSessionStore(),
});
```

---

## 4. HTTP 서버 및 프론트엔드 연동

Express를 사용하여 에이전트를 HTTP 엔드포인트로 노출하고, 프론트엔드에서는 `remoteAgent`를 통해 로컬 에이전트와 동일한 인터페이스로 통신합니다.

```typescript
// src/server.ts
import express from "express";
import cors from "cors";
import { expressHandler } from "@genkit-ai/express";
import { assistant } from "./assistant";

const app = express();
app.use(cors());
app.use(express.json());

app.post("/api/assistant", expressHandler(assistant));
app.post("/api/assistant/getSnapshot", expressHandler(assistant.getSnapshotDataAction));
app.post("/api/assistant/abort", expressHandler(assistant.abortAgentAction));

app.listen(3400, () => {
  console.log("agent server on http://localhost:3400");
});
```

---

## 5. 백그라운드 작업 분리 (Detached Turns)

시간이 오래 걸리는 작업(예: 리서치 작업)은 클라이언트 연결이 끊어져도 서버에서 계속 실행되도록 **`chat.detach()`**를 사용하여 분리할 수 있습니다.

```typescript
app.post("/api/assistant/research", async (req, res) => {
  const chat = assistant.chat();
  const task = await chat.detach(`Research ${req.body.topic}.`);
  res.json({ snapshotId: task.snapshotId });
});
```

클라이언트는 **스냅샷 ID(Snapshot ID)**를 통해 작업 상태(`pending`, `completed` 등)를 폴링(Polling)하고, 완료된 후 대화를 이어갈 수 있습니다.

---

## 6. 휴먼 인 the 루프 (Human-in-the-Loop) 승인 게이트

데이터 삭제나 송금 같이 위험한 작업은 **`defineInterrupt`**를 사용하여 실행을 일시 중단하고 **인간의 승인**을 거칠 수 있습니다.

```typescript
const deleteRecords = ai.defineInterrupt({
  name: "deleteRecords",
  description: "Deletes records matching a query. Requires human approval.",
  inputSchema: z.object({ query: z.string() }),
  outputSchema: z.object({ deleted: z.number() }),
});
```

모델이 인터럽트를 호출하면 작업이 일시 중지되며, 관리자가 내용을 확인한 후 `chat.resume()`을 통해 승인 결과를 전달하고 대화를 재개할 수 있습니다.

```typescript
if (res.interrupts.length > 0) {
  const gate = res.interrupts[0];
  const resumed = await chat.resume({
    respond: [gate.respond({ deleted: 42 })],
  });
  console.log("after approval:", resumed.text);
}
```

---

## 요약

Genkit Agents API를 활용하면 다음과 같은 강력한 이점을 얻을 수 있습니다:
- **Firestore**를 통한 영구적인 세션 상태 관리
- 클라이언트 연결 종료에 구애받지 않는 **백그라운드 작업 분리(Detached Turns)**
- **인터럽트(Interrupt)**를 활용한 안전한 휴먼 인 the 루프 승인 시스템
    