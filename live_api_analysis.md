# 🔬 Phân Tích Công Nghệ: Gemini Live API
> Phân tích dựa trên source code thực tế của `live-api-web-console` (Google LLC)

---

## 1. Tổng Quan Kiến Trúc

Gemini Live API là một **multimodal real-time AI API** cho phép giao tiếp hai chiều đồng thời qua **WebSocket** thay vì HTTP request/response truyền thống. Thay vì gửi một request và chờ response hoàn chỉnh, Live API duy trì một **persistent session** để xử lý audio, video và text theo thời gian thực.

```mermaid
graph TB
    subgraph Client["Client (Browser)"]
        MIC["🎤 Microphone\n(16kHz PCM16)"]
        CAM["📷 Webcam/Screen\n(JPEG frames)"]
        AR["AudioRecorder\naudio-recorder.ts"]
        AW["AudioWorkletNode\naudio-processing"]
        LC["GenAILiveClient\ngenai-live-client.ts"]
        AS["AudioStreamer\naudio-streamer.ts"]
        SPK["🔊 Speaker\n(24kHz PCM16)"]
    end

    subgraph API["Google GenAI Live API (WebSocket)"]
        WS["WebSocket Session"]
        GM["Gemini 2.5 Flash\nNative Audio"]
    end

    MIC --> AR --> AW
    AW -->|"base64 PCM16\n16kHz"| LC
    CAM -->|"base64 JPEG"| LC
    LC <-->|"WebSocket\nBidirectional"| WS
    WS --> GM
    GM -->|"audio/pcm\n24kHz"| WS
    WS -->|"ArrayBuffer\nPCM16"| LC
    LC -->|"emit('audio')"| AS
    AS -->|"Web Audio API\nScheduled playback"| SPK
```

---

## 2. Phân Tích Source Code Chi Tiết

### 2.1 [GenAILiveClient](file:///c:/HCMUS/DoAN/Live_API/live-api-web-console/src/lib/genai-live-client.ts#72-298) — Lõi Kết Nối WebSocket

**File:** [src/lib/genai-live-client.ts](file:///c:/HCMUS/DoAN/Live_API/live-api-web-console/src/lib/genai-live-client.ts)

Đây là class trung tâm, kế thừa từ `EventEmitter3` và bọc SDK `@google/genai`.

```typescript
// Kết nối WebSocket tới Gemini Live API
this._session = await this.client.live.connect({
  model,  // "models/gemini-2.5-flash-native-audio-latest"
  config, // responseModalities, speechConfig, tools...
  callbacks: { onopen, onmessage, onerror, onclose }
});
```

**Các Event được emit:**

| Event | Khi nào | Dữ liệu |
|-------|---------|----------|
| [open](file:///c:/HCMUS/DoAN/Live_API/live-api-web-console/src/lib/genai-live-client.ts#159-163) | WebSocket kết nối thành công | — |
| `setupcomplete` | Server xác nhận cấu hình | — |
| `audio` | Nhận audio chunk từ server | [ArrayBuffer](file:///c:/HCMUS/DoAN/Live_API/live-api-web-console/src/lib/utils.ts#65-73) (PCM16) |
| `content` | Nhận text/multimodal content | `LiveServerContent` |
| `toolcall` | Server yêu cầu gọi function | `LiveServerToolCall` |
| `toolcallcancellation` | Server hủy function call | — |
| `interrupted` | Server ngắt generation | — |
| `turncomplete` | Lượt phản hồi hoàn tất | — |
| [close](file:///c:/HCMUS/DoAN/Live_API/live-api-web-console/src/lib/genai-live-client.ts#169-176) | WebSocket đóng | `CloseEvent` |

**3 phương thức gửi dữ liệu:**

```typescript
// 1. Gửi audio/video realtime (base64 PCM16 hoặc JPEG)
sendRealtimeInput(chunks: Array<{ mimeType: string; data: string }>)

// 2. Gửi kết quả function call về server
sendToolResponse(toolResponse: LiveClientToolResponse)

// 3. Gửi text content
send(parts: Part | Part[], turnComplete: boolean = true)
```

**Xử lý message từ server ([onmessage](file:///c:/HCMUS/DoAN/Live_API/live-api-web-console/src/lib/audio-recorder.ts#84-87)):**

```typescript
// Audio response: tách riêng audio parts (audio/pcm)
const audioParts = parts.filter(p =>
  p.inlineData?.mimeType?.startsWith("audio/pcm")
);
// Decode base64 → ArrayBuffer → emit("audio", data)
const data = base64ToArrayBuffer(b64);
this.emit("audio", data);
```

Điểm quan trọng: server gửi audio stream theo **nhiều chunks nhỏ liên tiếp** (streaming), không phải một file hoàn chỉnh.

---

### 2.2 [AudioRecorder](file:///c:/HCMUS/DoAN/Live_API/live-api-web-console/src/lib/audio-recorder.ts#34-112) — Thu Âm Microphone

**File:** [src/lib/audio-recorder.ts](file:///c:/HCMUS/DoAN/Live_API/live-api-web-console/src/lib/audio-recorder.ts)

```typescript
// Sample rate 16kHz — chuẩn cho Speech-to-Text
constructor(public sampleRate = 16000)

// Capture từ microphone
this.stream = await navigator.mediaDevices.getUserMedia({ audio: true });
this.audioContext = await audioContext({ sampleRate: this.sampleRate });
this.source = this.audioContext.createMediaStreamSource(this.stream);
```

**AudioWorklet Pipeline:**

```
Microphone → MediaStreamAudioSourceNode
           → audio-recorder-worklet (Float32 → PCM16 Int16)
           → port.onmessage: emit("data", base64String)
           → [đồng thời] vu-meter worklet → emit("volume", level)
```

Tại sao dùng `AudioWorkletNode` thay vì `ScriptProcessorNode` cũ?
- Chạy trên **separate thread** (Audio Worklet thread), không block main thread
- Latency thấp hơn, không bị UI render giật

**Format audio gửi lên server:**
- Sample rate: **16kHz**
- Bit depth: **PCM16** (Int16, little-endian)
- Encoding: **Base64**
- MIME type: `"audio/pcm;rate=16000"`

---

### 2.3 [AudioStreamer](file:///c:/HCMUS/DoAN/Live_API/live-api-web-console/src/lib/audio-streamer.ts#22-252) — Phát Âm Thanh Từ AI

**File:** [src/lib/audio-streamer.ts](file:///c:/HCMUS/DoAN/Live_API/live-api-web-console/src/lib/audio-streamer.ts)

Đây là thành phần phức tạp nhất, xử lý **streaming audio playback** với buffer scheduling.

```typescript
private sampleRate: number = 24000;  // Server trả về 24kHz
private bufferSize: number = 7680;   // ~320ms mỗi buffer
private initialBufferTime: number = 0.1; // 100ms pre-buffer
```

**Pipeline phát âm thanh:**

```
Server PCM16 (24kHz) → base64ToArrayBuffer()
                      → _processPCM16Chunk(): Int16 → Float32 (÷32768)
                      → audioQueue[] (7680 samples/chunk)
                      → scheduleNextBuffer()
                      → AudioBufferSourceNode.start(scheduledTime)
                      → GainNode → AudioContext.destination → Speaker
```

**Scheduled Playback Algorithm:**

```typescript
// Lên lịch trước 200ms để tránh giật
const SCHEDULE_AHEAD_TIME = 0.2;

while (audioQueue.length > 0 &&
       scheduledTime < context.currentTime + SCHEDULE_AHEAD_TIME) {
  const source = context.createBufferSource();
  source.start(scheduledTime);          // Đặt thời điểm chính xác
  scheduledTime += audioBuffer.duration; // Nối tiếp liền mạch
}
```

**Tại sao cần buffer scheduling?** WebSocket nhận audio chunks theo thứ tự bất định (network jitter). Scheduling đảm bảo audio phát liền mạch, không bị ngắt quãng hay lặp.

**Hỗ trợ AudioWorklet phân tích:**
- `vumeter-out`: đo volume đầu ra để hiển thị visualizer

---

### 2.4 [useLiveAPI](file:///c:/HCMUS/DoAN/Live_API/live-api-web-console/src/hooks/use-live-api.ts#37-123) — React Hook

**File:** [src/hooks/use-live-api.ts](file:///c:/HCMUS/DoAN/Live_API/live-api-web-console/src/hooks/use-live-api.ts)

Hook này kết nối toàn bộ pipeline và quản lý state:

```typescript
// Model mặc định
const [model, setModel] = useState("models/gemini-2.5-flash-native-audio-latest");

// Kết nối event: client audio → AudioStreamer
const onAudio = (data: ArrayBuffer) =>
  audioStreamerRef.current?.addPCM16(new Uint8Array(data));

client
  .on("interrupted", stopAudioStreamer) // Dừng ngay khi bị ngắt
  .on("audio", onAudio);               // Phát audio streaming
```

---

### 2.5 [Altair.tsx](file:///c:/HCMUS/DoAN/Live_API/live-api-web-console/src/components/altair/Altair.tsx) — Ví Dụ Function Calling

**File:** [src/components/altair/Altair.tsx](file:///c:/HCMUS/DoAN/Live_API/live-api-web-console/src/components/altair/Altair.tsx)

Minh họa tích hợp **Function Calling** với Live API:

```typescript
// AI có thể gọi function này để render chart
const declaration: FunctionDeclaration = {
  name: "render_altair",
  description: "Displays an altair graph in json format.",
  parameters: { type: Type.OBJECT, properties: { json_graph: { type: Type.STRING } } }
};

// Config: dùng Gemini 2.5 Flash + voice Aoede + Google Search + function calling
setConfig({
  responseModalities: [Modality.AUDIO],
  speechConfig: { voiceConfig: { prebuiltVoiceConfig: { voiceName: "Aoede" } } },
  tools: [{ googleSearch: {} }, { functionDeclarations: [declaration] }],
});
```

---

## 3. Tech Stack Đầy Đủ

| Layer | Công nghệ |
|-------|-----------|
| **Frontend Framework** | React 18 + TypeScript 5 |
| **AI SDK** | `@google/genai` v0.14+ |
| **Real-time Protocol** | WebSocket (persistent session) |
| **Audio Input** | Web Audio API + AudioWorkletNode (16kHz PCM16) |
| **Audio Output** | Web Audio API + Scheduled Buffer (24kHz PCM16) |
| **State Management** | Zustand 5 |
| **Event System** | EventEmitter3 |
| **Visualization** | Vega-Lite + Vega-Embed |
| **AI Model** | Gemini 2.5 Flash Native Audio |
| **Styling** | SASS |

---

## 4. So Sánh: Live API vs Các Công Nghệ Khác

### 4.1 Live API vs TTS (Text-to-Speech) Truyền Thống

| Tiêu chí | Live API | TTS Truyền Thống (Google Cloud TTS, Azure TTS, ElevenLabs) |
|----------|----------|-----|
| **Mô hình hoạt động** | Bidirectional streaming (WebSocket) | Request → Response (HTTP REST) |
| **Latency** | ~300-600ms (streaming) | 500ms – 3s (phải generate xong mới phát) |
| **Input** | Audio + Video + Text (đồng thời) | Chỉ Text |
| **Output** | Audio + Text + Function calls (đồng thời) | Chỉ Audio |
| **Ngữ cảnh** | Duy trì toàn bộ conversation context | Không có context (stateless) |
| **Ngắt quãng** | AI tự detect khi người dùng ngắt lời → dừng ngay | Phải phát hết file |
| **Barge-in** | ✅ Có (server emit "interrupted") | ❌ Không |
| **Voice cloning** | ❌ Chưa hỗ trợ | ✅ ElevenLabs, Azure hỗ trợ |
| **Giọng tùy chỉnh** | Có sẵn (Aoede, Puck, Charon...) | Rất nhiều giọng + custom |
| **Độ tự nhiên** | Rất cao (end-to-end native audio) | Cao (nhưng thường nghe "robot" hơn) |
| **Chi phí** | Tính theo session/token | Tính theo số ký tự |
| **Use case tối ưu** | Voice assistant, AI conversation | Audiobook, IVR, accessibility |

### 4.2 Live API vs STT (Speech-to-Text) Riêng Lẻ

| Tiêu chí | Live API | STT Riêng Lẻ (Whisper, Google STT, Deepgram) |
|----------|----------|------|
| **Mô hình** | End-to-end (speech → AI → speech) | Chỉ speech → text |
| **Cần pipeline manual** | ❌ Không cần | ✅ Cần ghép với LLM + TTS |
| **Độ chính xác** | Phụ thuộc Gemini | Whisper large-v3 rất cao |
| **Offline** | ❌ Không | ✅ Whisper có thể offline |
| **Latency pipeline** | Thấp (1 hop) | Cao hơn (3 hops: STT→LLM→TTS) |
| **Tiếng Việt** | Khá tốt | Whisper xuất sắc |
| **Cost** | Cao hơn | Rẻ hơn nếu dùng open-source |

### 4.3 Live API vs Chat API (Gemini / GPT)

| Tiêu chí | Live API | Chat API (Gemini Pro, GPT-4) |
|----------|----------|-----|
| **Giao thức** | WebSocket (persistent) | HTTP REST (stateless) |
| **Stream response** | ✅ Token by token + streaming audio | ✅ SSE streaming (text only) |
| **Audio input/output** | ✅ Native | ❌ Cần base64 encode/decode |
| **Video input realtime** | ✅ Frame-by-frame | ❌ Chỉ static image |
| **Conversation memory** | Tự động (in-session) | Cần gửi lại history |
| **Function calling** | ✅ (có thể gọi mid-stream) | ✅ (sau khi response hoàn chỉnh) |
| **Độ phức tạp tích hợp** | Cao hơn | Đơn giản hơn |
| **Timeout** | Session-based (có giới hạn phút) | Per-request |

### 4.4 Live API vs WebRTC Voice Solutions (Daily.co, Agora AI)

| Tiêu chí | Live API | WebRTC AI (Daily.co + STT/LLM/TTS) |
|----------|----------|-----|
| **Infrastructure** | Managed (Google) | Phức tạp hơn |
| **Multimodal** | ✅ Built-in | Cần ghép nhiều dịch vụ |
| **Vendor lock-in** | Google | Ít hơn |
| **Multi-user** | ❌ 1-1 với AI | ✅ Hỗ trợ nhiều người |
| **Custom model** | ❌ Chỉ Gemini | ✅ Tùy ý |
| **Analytics** | Limited | Tốt hơn |

---

## 5. Luồng Dữ Liệu Hoàn Chỉnh

```
┌─────────────────────────── USER SPEAKS ──────────────────────────────┐
│                                                                        │
│  Microphone                                                            │
│      ↓ (getUserMedia)                                                 │
│  MediaStreamAudioSourceNode (16kHz)                                   │
│      ↓                                                                │
│  AudioWorkletNode "audio-recorder-worklet"                            │
│      Float32 samples → PCM16 Int16 (÷32768 ngược lại)                │
│      Int16ArrayBuffer → base64 string                                 │
│      ↓ port.onmessage                                                 │
│  AudioRecorder.emit("data", base64)                                   │
│      ↓                                                                │
│  GenAILiveClient.sendRealtimeInput([{                                 │
│      mimeType: "audio/pcm;rate=16000",                                │
│      data: base64String                                               │
│  }])                                                                  │
│      ↓ session.sendRealtimeInput()                                    │
│  ════════════ WebSocket ════════════                                   │
│      ↓                                                                │
│  Gemini 2.5 Flash Native Audio (xử lý)                               │
│      ↓                                                                │
│  LiveServerMessage.serverContent.modelTurn.parts[]                   │
│      ↓ (filter audio/pcm parts)                                      │
│  GenAILiveClient.emit("audio", ArrayBuffer) [streaming chunks]       │
│      ↓                                                                │
│  AudioStreamer.addPCM16(Uint8Array)                                   │
│      PCM16 Int16 → Float32 (÷32768)                                  │
│      → audioQueue[] (7680 samples chunks)                            │
│      → scheduleNextBuffer()                                           │
│      → AudioBufferSourceNode.start(scheduledTime)                    │
│      ↓                                                                │
│  GainNode → AudioContext.destination → Speaker                       │
│                                                                        │
└────────────────────────── AI SPEAKS ─────────────────────────────────┘
```

---

## 6. Tính Năng Nổi Bật Của Live API

### 6.1 Native Audio Processing (End-to-End)
Gemini 2.5 Flash **Native Audio** xử lý audio trực tiếp ở cả input và output — không qua bước text intermediary. Điều này giúp:
- Giữ được **prosody, intonation, emotion** tự nhiên hơn
- Phản ứng với **ngữ điệu** của người dùng (vd: câu hỏi vs câu khẳng định)
- Latency thấp hơn vì bỏ qua STT→LLM→TTS pipeline

### 6.2 Barge-in / Interruption Detection
Server tự phát hiện khi người dùng nói trong khi AI đang nói, và emit event `interrupted`. Client dừng phát audio ngay lập tức:

```typescript
client.on("interrupted", stopAudioStreamer);
```

### 6.3 Multimodal Input Đồng Thời

```typescript
// Gửi đồng thời audio + video
sendRealtimeInput([
  { mimeType: "audio/pcm;rate=16000", data: audioBase64 },
  { mimeType: "image/jpeg",           data: frameBase64 }
])
```

### 6.4 Function Calling Trong Session
AI có thể gọi bất kỳ function nào (Google Search, custom API...) trong một session, và kết quả được trả ngay vào context để tiếp tục cuộc hội thoại.

### 6.5 Voice Personalities
Các giọng built-in: **Aoede, Puck, Charon, Kore, Fenrir, Leda, Orus, Zephyr** — mỗi giọng có đặc tính, nhịp điệu riêng.

---

## 7. Khi Nào Dùng Live API vs Giải Pháp Khác?

### Dùng Live API khi:
- ✅ Cần **voice assistant** thực sự tự nhiên, có barge-in
- ✅ Cần xử lý **video realtime** (mô tả màn hình, phân tích camera)
- ✅ Cần tích hợp **nhanh** (all-in-one, không cần ghép STT+LLM+TTS)
- ✅ Cần **function calling** trong hội thoại giọng nói
- ✅ Demo, prototype, educational tools

### Dùng TTS riêng lẻ khi:
- ✅ Cần giọng **tùy chỉnh** (voice cloning)
- ✅ Ứng dụng **offline** (Coqui TTS, Piper)
- ✅ Cần đọc nội dung **dài** (audiobook, podcast)
- ✅ IVR system (tổng đài tự động)

### Dùng STT riêng lẻ (Whisper) khi:
- ✅ Cần **transcript** chính xác (meeting notes, subtitles)
- ✅ Tiếng Việt với **accent đa dạng**
- ✅ Cần **privacy** (local processing)

### Dùng Chat API (không có audio) khi:
- ✅ Chatbot text-only
- ✅ Backend API không có browser
- ✅ Cần nhiều **concurrent users** với cost thấp
- ✅ Không cần realtime

---

## 8. Hạn Chế & Bất Cập Của Live API

### 8.1 🎙️ Không Hỗ Trợ Voice Cloning

**Đây là hạn chế lớn nhất về mặt cá nhân hóa.**

Live API chỉ cho phép chọn từ **8 giọng built-in** cố định: `Aoede`, `Puck`, `Charon`, `Kore`, `Fenrir`, `Leda`, `Orus`, `Zephyr`.

```typescript
// Chỉ có thể làm vậy — không thể truyền voice sample từ bên ngoài
speechConfig: {
  voiceConfig: { prebuiltVoiceConfig: { voiceName: "Aoede" } }
}
```

**Không thể:**
- ❌ Upload audio/video mẫu để clone giọng người thật
- ❌ Cho AI học và bắt chước giọng từ một đoạn video
- ❌ Điều chỉnh pitch, tốc độ nói, accent

**Workaround — Hybrid Pipeline:**

Bỏ audio output của Live API, tự tổng hợp giọng riêng:

```
User nói → Live API (chỉ lấy TEXT response) → ElevenLabs / Coqui XTTS-v2 → Speaker
```

> ⚠️ **Đánh đổi:** Mất **streaming audio** và **barge-in** vì phải đợi full text trước khi TTS.

| Service Voice Cloning | Chất lượng | Open-source | Latency |
|----------------------|-----------|------------|---------|
| **ElevenLabs** | ⭐⭐⭐⭐⭐ | ❌ | ~500ms |
| **Coqui XTTS-v2** | ⭐⭐⭐⭐ | ✅ | ~1-2s local |
| **OpenVoice v2** | ⭐⭐⭐⭐ | ✅ | ~1s local |
| **Azure Custom Neural Voice** | ⭐⭐⭐⭐⭐ | ❌ | ~400ms |

---

### 8.2 ⏱️ Session Timeout & Mất Context

- Session giới hạn khoảng **~15 phút** mỗi kết nối
- Khi WebSocket đóng đột ngột (mất mạng, timeout) → **mất toàn bộ context hội thoại**
- Không có cơ chế auto-reconnect tích hợp trong SDK

**Workaround:** Lưu conversation history vào local state, khi reconnect gửi lại context qua [send()](file:///c:/HCMUS/DoAN/Live_API/live-api-web-console/src/lib/genai-live-client.ts#287-297).

---

### 8.3 🌐 Phụ Thuộc Hoàn Toàn Vào Internet

- **Không có offline mode** — mọi request đều qua Google servers
- Latency nhạy cảm với chất lượng mạng (WebSocket kém ổn định hơn HTTP trên mạng yếu)
- Không phù hợp cho ứng dụng cần **data sovereignty** hay môi trường mạng nội bộ

---

### 8.4 🔒 Vendor Lock-in Cứng

- Chỉ dùng được **Gemini models** của Google — không thể swap sang GPT-4o, Claude, Llama
- `@google/genai` SDK không tương thích với OpenAI-compatible standard
- Nếu Google thay đổi pricing hoặc deprecate model → phải rewrite toàn bộ integration

---

### 8.5 💸 Chi Phí Khó Kiểm Soát

- Tính phí theo **audio duration** (input + output) **và** tokens — khó estimate budget
- Session dài = chi phí tăng tuyến tính
- Free tier có quota thấp — dễ bị overage khi nhiều user dùng đồng thời

---

### 8.6 👥 Không Hỗ Trợ Multi-user

- Mỗi WebSocket session là **1-1** giữa một client và AI
- Không thể tạo "room" cho nhiều người cùng nói chuyện với một AI
- Scale nhiều user = nhiều session = chi phí nhân lên tuyến tính

---

### 8.7 🖥️ Ràng Buộc Browser & HTTPS

```typescript
navigator.mediaDevices.getUserMedia({ audio: true }); // Chỉ hoạt động trên HTTPS!
const audioCtx = new AudioContext();                  // Không có trong Node.js
```

- **Không dùng được trong Node.js/server-side** vì phụ thuộc `Web Audio API`, `MediaDevices`
- `getUserMedia` bắt buộc **HTTPS** (hoặc `localhost`) — deployment phức tạp hơn
- Không hỗ trợ trình duyệt cũ (IE, Safari < 14.1)

---

### 8.8 🔇 Audio Có Thể Giật Khi Mạng Kém

Dù có buffer scheduling 200ms, trong điều kiện mạng yếu:
- Audio bị ngắt quãng giữa các chunk
- Không có **Forward Error Correction** như WebRTC — packet đến muộn tạo khoảng trống
- Không phù hợp cho môi trường mạng không ổn định

---

### 8.9 📊 Bảng Tổng Hợp Hạn Chế

| Hạn chế | Mức độ | Có workaround? |
|---------|--------|----------------|
| Không voice cloning | 🔴 Cao | ✅ Hybrid TTS pipeline (mất barge-in) |
| Session timeout | 🟡 Trung bình | ✅ Reconnect + lưu context |
| Không offline | 🔴 Cao | ❌ Không |
| Vendor lock-in | 🟡 Trung bình | ❌ Phải rewrite |
| Chi phí khó đoán | 🟡 Trung bình | ✅ Set quota alert |
| Không multi-user | 🟡 Trung bình | ✅ Multiple sessions |
| Chỉ chạy trên browser | 🔴 Cao | ⚠️ SDK server-side còn hạn chế |
| Audio giật khi mạng kém | 🟡 Trung bình | ✅ Tăng buffer size |

---

## 9. Kết Luận

Gemini Live API đại diện cho **thế hệ mới** của human-AI interaction: thay vì gõ text và đọc response, người dùng nói chuyện tự nhiên và AI phản hồi tức thì bằng giọng nói.

**Điểm khác biệt cốt lõi** so với pipeline STT→LLM→TTS truyền thống:

```
Truyền thống: Voice → TEXT → LLM → TEXT → Voice  (3 hops, latency cao)
Live API:      Voice ──────────────────→ Voice     (1 hop, native audio)
```

Dự án `live-api-web-console` là một **reference implementation** xuất sắc, minh họa cách xây dựng một voice AI console hoàn chỉnh chỉ với ~300 dòng code lõi, nhờ vào kiến trúc event-driven sạch sẽ và Web Audio API hiện đại.
