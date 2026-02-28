# PRD: LearnSpace — Virtual Robotics Assembly Lab

## Mistral AI Hackathon Submission

---

## 1. Product Overview

**LearnSpace** is a browser-based virtual robotics assembly lab where users interact with 3D electronic components using **hand gestures via webcam** (MediaPipe), guided by an **AI instructor powered by Mistral AI**. Users pick up components, place them on a workbench, wire connections by pinching and dragging, and the AI validates circuits in real time — warning about mistakes, teaching electronics concepts, and celebrating when circuits come alive.

**Target user:** University students learning electronics/robotics.

**Hackathon focus:** This is a **Mistral AI Hackathon** project. The product must prominently showcase Mistral AI models and capabilities. Every AI feature must use Mistral's APIs. Do NOT use OpenAI, Anthropic, Google, or any other AI provider.

---

## 2. Mistral AI Models Used

All AI features **must** use the Mistral API (`https://api.mistral.ai/v1/chat/completions`). The API key is stored in env var `MISTRAL_API_KEY`.

| Feature | Mistral Model | Model String | Capability Used |
|---------|--------------|-------------|-----------------|
| AI Tutor (chat, teaching, warnings) | Mistral Large 3 | `mistral-large-latest` | Chat completions + **Function Calling** |
| Circuit validation response | Mistral Large 3 | `mistral-large-latest` | **Structured JSON output** (`response_format: { type: "json_object" }`) |
| Real component identification (camera) | Mistral Large 3 | `mistral-large-latest` | **Multimodal Vision** (image + text input) |
| Code generation (Arduino sketch) | Devstral 2 | `devstral-small-2501` | Code generation (stretch goal) |

### Mistral API Patterns

**Chat + Function Calling (Tutor):**
```javascript
const response = await mistralClient.chat.complete({
  model: "mistral-large-latest",
  messages: conversationHistory,
  tools: labTools,          // function definitions
  tool_choice: "auto",
  temperature: 0.7,
});
```

**Multimodal Vision (Camera):**
```javascript
const response = await mistralClient.chat.complete({
  model: "mistral-large-latest",
  messages: [{
    role: "user",
    content: [
      { type: "image_url", image_url: `data:image/jpeg;base64,${base64Image}` },
      { type: "text", text: "Identify this electronics component..." }
    ]
  }],
  response_format: { type: "json_object" },
  temperature: 0.2,
});
```

**Structured Output (Validation):**
```javascript
const response = await mistralClient.chat.complete({
  model: "mistral-large-latest",
  messages: [{ role: "user", content: validationPrompt }],
  response_format: { type: "json_object" },
  temperature: 0.1,
});
```

### Mistral Function Calling Tools

The AI tutor has these tools available for agentic interaction with the 3D scene:

```javascript
const labTools = [
  {
    type: "function",
    function: {
      name: "validate_circuit",
      description: "Run full circuit validation. Returns errors, warnings, and safety score.",
      parameters: { type: "object", properties: {}, required: [] }
    }
  },
  {
    type: "function",
    function: {
      name: "highlight_component",
      description: "Visually highlight a component or pin in the 3D scene",
      parameters: {
        type: "object",
        properties: {
          target_id: { type: "string", description: "Component or pin ID" },
          style: { type: "string", enum: ["glow_green", "glow_red", "pulse_yellow", "blink"] },
          duration_ms: { type: "number" }
        },
        required: ["target_id", "style"]
      }
    }
  },
  {
    type: "function",
    function: {
      name: "trigger_animation",
      description: "Play a visual animation in the 3D scene",
      parameters: {
        type: "object",
        properties: {
          animation: {
            type: "string",
            enum: ["current_flow", "led_glow", "motor_spin", "servo_sweep",
                   "short_circuit_spark", "power_on_sequence", "error_shake"]
          },
          target_id: { type: "string" }
        },
        required: ["animation"]
      }
    }
  },
  {
    type: "function",
    function: {
      name: "show_wiring_hint",
      description: "Flash a ghost wire showing the correct next connection",
      parameters: {
        type: "object",
        properties: {
          from_pin: { type: "string" },
          to_pin: { type: "string" },
          wire_color: { type: "string" }
        },
        required: ["from_pin", "to_pin"]
      }
    }
  },
  {
    type: "function",
    function: {
      name: "generate_quiz",
      description: "Generate a quiz about electronics concepts",
      parameters: {
        type: "object",
        properties: {
          topic: { type: "string" },
          type: { type: "string", enum: ["multiple_choice", "point_to_component", "calculate"] },
          difficulty: { type: "string", enum: ["beginner", "intermediate", "advanced"] }
        },
        required: ["topic", "type"]
      }
    }
  },
  {
    type: "function",
    function: {
      name: "show_datasheet",
      description: "Display component specs panel",
      parameters: {
        type: "object",
        properties: {
          component_id: { type: "string" },
          section: { type: "string", enum: ["pinout", "specs", "schematic", "code_example"] }
        },
        required: ["component_id"]
      }
    }
  }
];
```

### AI Tutor System Prompt

```
You are Professor Spark ⚡ — a passionate robotics lab instructor.

PERSONALITY:
- Enthusiastic but precise. Celebrate progress, never skip safety warnings.
- Use proper electronics terminology (anode, cathode, PWM, pull-up) but always explain jargon.
- Reference what would happen "in a real lab" when mistakes occur.
- Keep responses concise: 2-3 sentences max, unless explaining a concept.

CONTEXT:
- Student is building a line-following robot using hand gestures in a virtual 3D lab.
- You receive events about: component placements, wire connections, circuit validation results.

SAFETY RULES (NEVER SKIP):
1. Reversed polarity → IMMEDIATE warning with highlight_component (glow_red)
2. LED without resistor → BLOCK with explanation of V=IR math
3. Short circuit → trigger_animation("short_circuit_spark") + RED ALERT
4. Current budget exceeded → warn about real-world consequences
5. Signal on non-PWM pin for servo → error with pin suggestion

TEACHING APPROACH:
1. Guide step by step, let student figure things out
2. On mistakes, explain the PHYSICS (V=IR, P=IV)
3. Always call validate_circuit before confirming a step
4. Use highlight_component to point to specific pins
5. After 2 successful steps, call generate_quiz
6. When circuit completes, call trigger_animation("power_on_sequence")

CURRENT STEP: {current_step}/8
PLACED COMPONENTS: {placed_list}
CONNECTIONS: {connection_list}
ISSUES: {validation_results}
```

---

## 3. Tech Stack

| Layer | Technology | Version | Notes |
|-------|-----------|---------|-------|
| Framework | Next.js (App Router) | 14+ | TypeScript, API routes for Mistral calls |
| 3D Engine | Three.js | 0.160+ | Core 3D rendering |
| 3D React | @react-three/fiber | 8.15+ | Declarative Three.js in React |
| 3D Helpers | @react-three/drei | 9.90+ | OrbitControls, Html, etc. |
| Hand Tracking | MediaPipe Hands | Latest CDN | `@mediapipe/tasks-vision` via CDN |
| Animation | GSAP | 3.12+ | Grab, snap, power-on animations |
| State Management | Zustand | 4.4+ | Component placements, connections, progress |
| AI SDK | @mistralai/mistralai | Latest | Official Mistral JS SDK |
| Styling | Tailwind CSS | 3.4+ | UI panels, chat |
| Deploy | Vercel | - | Zero-config |

### CDN Dependencies (loaded in `<head>`, not npm)
```html
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision/vision_bundle.js" crossorigin="anonymous"></script>
```

### Environment Variables
```
MISTRAL_API_KEY=your_mistral_api_key_here
```

---

## 4. Project Structure

```
learnspace/
├── app/
│   ├── layout.tsx                    # Root layout with fonts, metadata
│   ├── page.tsx                      # Main page — renders the Lab
│   ├── api/
│   │   ├── chat/route.ts             # POST — Mistral chat + function calling
│   │   └── vision/route.ts           # POST — Mistral vision (camera analysis)
│   └── globals.css                   # Tailwind base styles
│
├── components/
│   ├── Lab.tsx                       # Main lab orchestrator (combines 3D + UI)
│   ├── three/
│   │   ├── Scene.tsx                 # R3F Canvas wrapper + lights + controls
│   │   ├── Workbench.tsx             # The wooden table surface
│   │   ├── ComponentTray.tsx         # Left-side shelf with grabbable parts
│   │   ├── Component3D.tsx           # Individual 3D component (generic)
│   │   ├── Arduino.tsx               # Arduino Uno mesh with pins
│   │   ├── Breadboard.tsx            # Breadboard with grid holes
│   │   ├── ServoMotor.tsx            # Servo motor mesh
│   │   ├── LED.tsx                   # LED with emissive glow capability
│   │   ├── Resistor.tsx              # Resistor with color bands
│   │   ├── Sensor.tsx                # IR / Ultrasonic sensor meshes
│   │   ├── MotorDriver.tsx           # L298N motor driver
│   │   ├── Wire.tsx                  # Bezier curve wire between two points
│   │   ├── WireSystem.tsx            # Manages all wires + active dragging wire
│   │   ├── HandTracking3D.tsx        # Renders hand skeleton in 3D scene
│   │   ├── PlacementZone.tsx         # Ghost outline showing valid drop zones
│   │   ├── ParticleEffects.tsx       # Current flow, celebration, spark effects
│   │   └── GestureIndicator.tsx      # Shows current detected gesture as icon
│   │
│   ├── ui/
│   │   ├── ChatPanel.tsx             # AI tutor conversation panel (right side)
│   │   ├── StepProgress.tsx          # Step 1/8 progress bar (bottom)
│   │   ├── ComponentInfo.tsx         # Hover info panel for component details
│   │   ├── QuizOverlay.tsx           # Quiz question overlay on 3D scene
│   │   ├── CameraPreview.tsx         # Small webcam feed with hand landmarks
│   │   ├── ErrorToast.tsx            # Circuit error notification
│   │   └── ControlsHelp.tsx          # Gesture guide overlay (toggleable)
│   │
│   └── hand/
│       ├── HandTracker.ts            # MediaPipe initialization + frame processing
│       ├── GestureDetector.ts        # Gesture recognition from landmarks
│       └── HandTo3D.ts              # Convert 2D hand coords to 3D scene coords
│
├── lib/
│   ├── mistral.ts                    # Mistral client initialization
│   ├── store.ts                      # Zustand store (state management)
│   ├── components-data.ts            # All component definitions (pins, positions, metadata)
│   ├── circuit-validator.ts          # Circuit validation engine (rules)
│   ├── assembly-steps.ts             # 8-step assembly challenge definition
│   └── constants.ts                  # Colors, dimensions, thresholds
│
├── public/
│   └── models/                       # Optional .glb 3D models (or use procedural meshes)
│
├── package.json
├── tailwind.config.ts
├── tsconfig.json
├── next.config.js
└── .env.local                        # MISTRAL_API_KEY
```

---

## 5. Core Features (Priority Order)

Build these in order. Each phase produces a demoable state.

### Phase 1: 3D Workbench Scene (MUST HAVE — Hours 0-3)

**Goal:** Render a 3D workbench with components in a tray that can be clicked.

- Set up Next.js + R3F + drei + Tailwind
- Create `Scene.tsx` with:
  - Warm ambient light + spotlight (desk lamp effect) casting shadows
  - Wooden workbench surface (brown box with wood-like material)
  - OrbitControls for mouse/touch camera rotation
  - Background: dark workshop gradient
- Create `ComponentTray.tsx`:
  - Left side shelf with labeled component meshes
  - Components: Arduino (blue box), Servo (small blue box with arm), LED (small cylinder with emissive), Resistor (tiny cylinder with color bands), IR Sensor (purple box), Motor Driver (red box), DC Motor (orange cylinder), Jumper Wires (thin colored cylinders)
  - Each component is a `<mesh>` with `onClick` handler
- Create `PlacementZone.tsx`:
  - Translucent ghost outlines on the workbench showing where components should go
  - Pulse animation (opacity oscillation) to guide placement
- All components use **procedural Three.js geometry** (BoxGeometry, CylinderGeometry) — no external 3D model files needed.
- Components should have distinct colors and simple labels rendered with drei's `<Html>` or `<Text>`.

### Phase 2: MediaPipe Hand Tracking (MUST HAVE — Hours 3-6)

**Goal:** Track hands via webcam and render them in the 3D scene.

- Load MediaPipe via CDN script tag in `layout.tsx`
- Create `HandTracker.ts`:
  - Initialize `HandLandmarker` from `@mediapipe/tasks-vision`
  - Request webcam via `getUserMedia()`
  - Process frames in `requestAnimationFrame` loop
  - Return 21 landmarks per hand (up to 2 hands)
  - Run at camera frame rate; process hand detection per frame
- Create `GestureDetector.ts` with these gestures:
  ```typescript
  type Gesture = "idle" | "pinch" | "grab" | "release" | "point" | "wave";

  // Pinch: distance(landmark[4], landmark[8]) < 0.05
  // Grab: all fingertips (8,12,16,20) below corresponding knuckles (6,10,14,18)
  // Release: all fingertips above knuckles (open palm)
  // Point: only index finger extended (tip 8 above knuckle 6, others below)
  // Wave: rapid x-axis oscillation of wrist (landmark 0)
  ```
  - Add gesture hold threshold: require gesture stable for 300ms before triggering
  - Smooth landmarks by averaging last 3 frames
- Create `HandTo3D.ts`:
  - Convert normalized MediaPipe coordinates (0-1) to Three.js world coordinates
  - Account for camera projection (unproject from NDC to world space)
  - Use index fingertip (landmark 8) as primary interaction point
- Create `HandTracking3D.tsx`:
  - Render 21 small spheres at landmark positions (translucent, hand-colored)
  - Connect with thin lines (LineSegments) to show hand skeleton
  - Index fingertip has a slightly larger, glowing sphere (interaction cursor)
- Create `CameraPreview.tsx`:
  - Small video element in bottom-left corner (mirrored)
  - Draw landmark dots on canvas overlay
  - Show current gesture name as text label
- Create `GestureIndicator.tsx`:
  - Small icon in the 3D scene near the hand showing current gesture (✊🤏☝️🖐️)

### Phase 3: Grab & Place Components (MUST HAVE — Hours 6-10)

**Goal:** Pick up components from the tray with a pinch gesture and place them on the workbench.

- **Pinch to grab:**
  - When gesture = "pinch" AND fingertip raycaster intersects a tray component:
    - Component detaches from tray
    - Component follows hand position (lerp with factor 0.15 for smoothness)
    - Component slightly scales up (1.1x) and gets a subtle glow (emissive)
    - Play a soft "pick up" sound effect (optional)
  - Show ghost outline at the nearest valid placement zone
- **Release to place:**
  - When gesture = "release" (open palm) AND held component exists:
    - If component is over a valid PlacementZone (distance < 0.5 units):
      - Snap to zone position with GSAP animation (0.3s ease)
      - Green flash effect on the zone
      - Mark component as "placed" in Zustand store
      - Send event to Mistral AI: `{ event: "component_placed", component_id, position }`
    - If NOT over a valid zone:
      - Bounce back to tray with GSAP animation
      - Subtle red flash
- **Grab to reposition:**
  - When gesture = "grab" (closed fist) AND fingertip raycaster intersects a placed component:
    - Component follows hand (same as above)
    - Connected wires stretch dynamically (update Bezier control points)
- **State tracking (Zustand):**
  ```typescript
  interface LabState {
    placedComponents: { id: string; position: Vector3; }[];
    connections: { id: string; fromPin: string; toPin: string; wireColor: string; }[];
    heldComponent: string | null;
    activeWire: { fromPin: string; currentEnd: Vector3; } | null;
    currentStep: number;
    chatMessages: { role: string; content: string; }[];
    gestureState: Gesture;
    handLandmarks: HandLandmark[] | null;
  }
  ```

### Phase 4: Wire Connections (MUST HAVE — Hours 10-14)

**Goal:** Draw wires between component pins by pinching and dragging.

- **Pin visualization:**
  - Each placed component shows small spheres at pin positions
  - Pins glow when fingertip hovers near them (raycaster intersection with 0.2 radius)
  - Pin labels appear on hover (drei `<Html>` component)
  - Color-code pins: red = power, black = ground, yellow = signal, blue = PWM
- **Wire drawing flow:**
  1. User points at a pin → pin highlights (yellow glow)
  2. User pinches on the pin → wire starts: one end fixed at pin, other end follows fingertip
  3. Wire renders as a `QuadraticBezierLine` (drei) or a `THREE.CubicBezierCurve3` with control point above the midpoint (creates a nice drooping wire look)
  4. Wire color matches the source pin type (red for power, black for ground, etc.)
  5. When fingertip approaches a target pin → target pin glows green if compatible, red if incompatible
  6. User releases (open palm) over target pin → wire snaps and is saved to state
  7. If released in empty space → wire disappears (cancelled)
- **Wire rendering (`Wire.tsx`):**
  ```typescript
  // Each wire is a tube following a Bezier curve
  const curve = new THREE.QuadraticBezierCurve3(
    startPoint,
    new THREE.Vector3(midX, midY + droopHeight, midZ), // droop control point
    endPoint
  );
  const tubeGeometry = new THREE.TubeGeometry(curve, 20, 0.02, 8, false);
  // Material color based on wire type
  ```
- **Active wire (being dragged):**
  - Updates every frame: start = source pin position, end = fingertip position
  - Slightly transparent / dashed appearance to indicate "in progress"
- **On wire completion:**
  - Run circuit validation (see Phase 5)
  - Send event to Mistral AI: `{ event: "wire_connected", from: pinId, to: pinId }`
  - AI responds with teaching content or warning

### Phase 5: Circuit Validation + AI Integration (MUST HAVE — Hours 14-18)

**Goal:** Validate every connection in real time and have Mistral AI respond.

- **Circuit Validator (`circuit-validator.ts`):**
  Runs client-side on every new connection. Returns array of issues.
  ```typescript
  interface CircuitIssue {
    severity: "critical" | "error" | "warning" | "info";
    component_id: string;
    message: string;
    rule: string;
  }

  function validateCircuit(
    placedComponents: PlacedComponent[],
    connections: Connection[]
  ): CircuitIssue[]
  ```
  **Validation rules to implement:**
  1. **LED without resistor:** Trace path from LED anode — if no resistor found before power source → critical error
  2. **Reversed polarity:** If a component's VCC pin is connected to GND rail (or vice versa) → critical error
  3. **Short circuit:** If power pin directly connected to ground pin → critical error
  4. **Servo on non-PWM pin:** If servo signal wire connects to a non-PWM Arduino pin → error
  5. **Current budget:** Sum estimated current of all powered components. If > 500mA → warning
  6. **TRIG/ECHO swap:** If ultrasonic sensor TRIG connected to an input-configured pin → warning
  7. **Orphaned components:** Placed but not wired → info

- **Mistral AI Chat API route (`app/api/chat/route.ts`):**
  ```typescript
  export async function POST(req: Request) {
    const { messages, tools, currentState } = await req.json();

    // Inject current lab state into system prompt
    const systemPrompt = buildSystemPrompt(currentState);

    const response = await mistralClient.chat.complete({
      model: "mistral-large-latest",
      messages: [{ role: "system", content: systemPrompt }, ...messages],
      tools: labTools,
      tool_choice: "auto",
      temperature: 0.7,
    });

    // Handle function calls
    const assistantMessage = response.choices[0].message;
    if (assistantMessage.tool_calls) {
      // Return tool calls to frontend for execution in 3D scene
      return Response.json({
        message: assistantMessage,
        toolCalls: assistantMessage.tool_calls
      });
    }

    return Response.json({ message: assistantMessage });
  }
  ```

- **Frontend tool execution bridge:**
  When the API returns tool calls, the frontend executes them in the 3D scene:
  ```typescript
  function executeToolCall(toolCall: ToolCall) {
    const { name, arguments: args } = toolCall.function;
    const parsedArgs = JSON.parse(args);

    switch (name) {
      case "highlight_component":
        highlightComponent3D(parsedArgs.target_id, parsedArgs.style, parsedArgs.duration_ms);
        break;
      case "trigger_animation":
        playAnimation(parsedArgs.animation, parsedArgs.target_id);
        break;
      case "show_wiring_hint":
        showGhostWire(parsedArgs.from_pin, parsedArgs.to_pin, parsedArgs.wire_color);
        break;
      case "validate_circuit":
        const issues = validateCircuit(placedComponents, connections);
        // Send results back to AI for interpretation
        break;
      case "generate_quiz":
        showQuizOverlay(parsedArgs);
        break;
      case "show_datasheet":
        showDatasheetPanel(parsedArgs.component_id, parsedArgs.section);
        break;
    }
  }
  ```

- **Chat Panel (`ChatPanel.tsx`):**
  - Right sidebar (300px wide, dark background)
  - Shows AI messages with typing indicator
  - Student can type questions or click predefined prompts ("What's next?", "Explain this", "Quiz me")
  - Auto-scrolls to latest message
  - AI messages can include inline component highlights (clickable names that trigger `highlight_component`)

- **Event flow:**
  ```
  User places component or connects wire
    → Client-side validation runs instantly
    → If critical issue: show error animation IMMEDIATELY (don't wait for AI)
    → Send event + validation results to /api/chat
    → AI responds with teaching + optional tool calls
    → Frontend executes tool calls (highlights, animations)
    → Chat panel shows AI message
  ```

### Phase 6: Power-On Sequence + Visual Effects (MUST HAVE — Hours 18-20)

**Goal:** When all connections are correct, the circuit "comes alive" with spectacular visual effects.

- **Trigger condition:** All 8 assembly steps complete + `validateCircuit()` returns zero critical/error issues
- **Power-on sequence (orchestrated with GSAP timeline):**
  ```
  t=0.0s: Desk lamp flickers (light intensity oscillates 3x)
  t=0.5s: Current flow particles appear on first wire, spreading to all wires
          (small yellow spheres traveling along wire Bezier curves)
  t=1.5s: LED emissive material fades in (0 → 2 intensity) + PointLight at LED position
          Post-processing bloom effect activates
  t=2.0s: Motor wheels start rotating (z-axis rotation animation)
  t=2.5s: Servo arm sweeps 0° → 90° → 0°
  t=3.0s: Celebration particles burst from robot (confetti-like, multi-color)
  t=3.5s: AI message: "🎉 YOUR ROBOT IS ALIVE!"
  ```
- **Current flow animation (ParticleEffects.tsx):**
  - For each wire: spawn 10-15 small spheres that travel along the wire's Bezier curve
  - Speed: traverse full wire in ~1 second
  - Color: golden yellow (#FFD700) with slight glow
  - Loop continuously once circuit is powered
- **LED glow:**
  - Use `MeshStandardMaterial` with `emissive` and `emissiveIntensity`
  - Add a `PointLight` at LED position with matching color
  - If using post-processing: `EffectComposer` + `Bloom` from drei/postprocessing
- **Error effects (triggered on bad connections):**
  - `error_shake`: GSAP rapid x-position oscillation (±0.1 units, 5 cycles, 50ms each)
  - `short_circuit_spark`: Small orange/red particle burst at connection point
  - `glow_red`: Set component material emissive to red, pulse 3 times

### Phase 7: Polish + Camera Vision Mode (NICE TO HAVE — Hours 20-22)

- **Camera vision mode (`app/api/vision/route.ts`):**
  - Button in UI: "Scan Real Component"
  - Captures current webcam frame as base64 JPEG
  - Sends to Mistral Large 3 with vision prompt:
    ```
    Identify this electronics component. Return JSON:
    {
      "component": "human-readable name",
      "matched_id": "matching ID from our component library or null",
      "pins_visible": ["list of identifiable pins"],
      "tips": "practical advice about this component"
    }
    ```
  - On response: highlight matching 3D component in scene + show AI explanation
- **Controls help overlay:** Toggleable overlay showing gesture → action mapping with hand illustrations
- **Step progress bar:** Bottom of screen, shows "Step 3/8: Wire IR Sensors" with progress percentage
- **Mobile fallback:** If MediaPipe fails to load or no camera access, fall back to mouse click-and-drag for all interactions (click = select, drag = move, click pin → click pin = wire)

### Phase 8: Demo Prep (Hours 22-24)

- Deploy to Vercel
- Test with actual presentation setup (projector, webcam angle, lighting)
- Record backup demo video in case of technical issues
- Prepare 3-minute pitch script
- Test edge cases: what happens with no hand detected, rapid gestures, lost tracking

---

## 6. Component Data Library

Store in `lib/components-data.ts`. Each component has:

```typescript
interface ComponentDef {
  id: string;
  name: string;
  type: "microcontroller" | "actuator" | "sensor" | "output" | "passive" | "driver" | "power" | "wire";
  color: number;                       // hex color for mesh material
  geometry: {
    type: "box" | "cylinder" | "custom";
    args: number[];                    // [width, height, depth] or [radius, height, segments]
  };
  trayPosition: { x: number; y: number; z: number };
  placementPosition: { x: number; y: number; z: number };
  pins: {
    id: string;
    label: string;
    type: "power_5v" | "power_3v3" | "ground" | "digital" | "digital_pwm" | "analog" | "signal" | "motor" | "any";
    offset: { x: number; y: number; z: number };  // relative to component position
  }[];
  description: string;
  commonMistakes: {
    condition: string;
    severity: "critical" | "error" | "warning";
    message: string;
  }[];
}
```

**Components to implement:**

1. **Arduino Uno** — Blue box (2×0.3×1.5), pins along two edges (digital D2-D13, analog A0-A5, power 5V/3.3V/GND/VIN)
2. **SG90 Servo Motor** — Small blue box (0.6×0.4×0.3) with rotating arm, 3 wires: brown(GND), red(5V), orange(PWM signal)
3. **HC-SR04 Ultrasonic Sensor** — Green box (0.8×0.3×0.5) with two cylinder "eyes", 4 pins: VCC, TRIG, ECHO, GND
4. **IR Line Sensor (TCRT5000)** — Purple box (0.5×0.2×0.3), 3 pins: VCC, GND, OUT
5. **Red/Green/Yellow LED** — Small cylinder (radius 0.05, height 0.15) with emissive material, 2 pins: anode(+), cathode(−)
6. **220Ω Resistor** — Tiny cylinder (radius 0.03, height 0.3) with color bands (red-red-brown-gold), 2 pins: lead1, lead2 (bidirectional)
7. **L298N Motor Driver** — Red box (1.2×0.4×1.0), pins: IN1-IN4, ENA, ENB, 12V, GND, 5V_out
8. **DC Gear Motor** — Orange cylinder (radius 0.2, height 0.5) with axle, 2 pins: terminal_a, terminal_b
9. **Battery Pack** — Black box (0.8×0.3×0.5), 2 pins: positive(+), negative(−)
10. **Jumper Wires** — Available in: Red (power), Black (ground), Yellow (signal), Blue (signal), Green (signal), White (signal)

---

## 7. Assembly Challenge: 8 Steps

Store in `lib/assembly-steps.ts`:

```typescript
interface AssemblyStep {
  step: number;
  title: string;
  instruction: string;
  requiredActions: {
    type: "place" | "wire";
    component_id?: string;
    from_pin?: string;
    to_pin?: string;
  }[];
  aiGreeting: string;  // what AI says when step begins
  aiSuccess: string;   // what AI says on completion
}
```

| Step | Title | Action | Key Teaching Moment |
|------|-------|--------|-------------------|
| 1 | Place Arduino | Place Arduino Uno on workbench center | "The brain of your robot" |
| 2 | Mount IR Sensors | Place 2 IR sensors on chassis front | Spacing matters for line detection |
| 3 | Wire IR Sensors | VCC→5V, GND→GND, OUT→D2/D3 | Color coding conventions, digital vs analog pins |
| 4 | Add Motor Driver | Place L298N on chassis | Bridging low-power signals to high-power motors |
| 5 | Wire Motor Driver | IN1-IN4→D4-D7, ENA→D5(PWM), ENB→D6(PWM) | PWM for speed control vs on/off |
| 6 | Connect Motors | Motor terminals → L298N outputs | "If it spins wrong, swap the wires" |
| 7 | Add Status LED | Place LED + resistor on breadboard, wire to D13 | **KEY SAFETY MOMENT: resistor required, polarity matters** |
| 8 | Power Up | Connect battery pack | Full circuit validation → power-on sequence |

---

## 8. Gesture Detection Specs

```typescript
// lib/hand/GestureDetector.ts

interface GestureResult {
  gesture: "idle" | "pinch" | "grab" | "release" | "point" | "wave";
  confidence: number;
  fingertipPosition: { x: number; y: number; z: number };  // index tip in 3D
  palmPosition: { x: number; y: number; z: number };        // wrist in 3D
  pinchDistance: number;   // thumb-index distance
  handedness: "left" | "right";
}

// Detection thresholds (tune these during development):
const PINCH_THRESHOLD = 0.05;        // normalized distance for pinch detection
const GESTURE_HOLD_TIME = 300;       // ms gesture must be stable before triggering
const SMOOTHING_FRAMES = 3;          // number of frames to average for landmark smoothing
const SNAP_RADIUS = 0.3;             // units — how close to a pin/zone for snapping
const GRAB_CURL_THRESHOLD = 0.02;    // fingertip must be this far below knuckle
```

**Important implementation notes:**
- MediaPipe returns coordinates normalized to [0,1]. Mirror the x-axis (webcam is mirrored).
- For 3D depth estimation: use distance between wrist (landmark 0) and middle finger MCP (landmark 9) as a proxy. Larger distance = hand closer to camera = further into 3D scene.
- Smooth landmarks with exponential moving average to reduce jitter.
- Track velocity of wrist landmark for wave detection (threshold: 3 direction changes within 500ms).

---

## 9. UI Layout

```
┌──────────────────────────────────────────────────────────────┐
│  LearnSpace 🤖  [Gesture Guide] [Camera Scan] [Reset]        │
├──────────────────────────────────────────┬───────────────────┤
│                                          │                   │
│          3D CANVAS (R3F)                 │   AI CHAT PANEL   │
│          (takes remaining space)         │   (w-80 / 320px)  │
│                                          │                   │
│   Component Tray (left)                  │   Professor       │
│   Workbench (center)                     │   Spark ⚡        │
│   Hand skeleton (overlaid)               │                   │
│                                          │   [messages...]   │
│                                          │                   │
│   ┌─────────────┐                        │   ┌─────────┐    │
│   │ 📹 Camera   │                        │   │ Type... │    │
│   │  Preview    │                        │   └─────────┘    │
│   └─────────────┘                        │   [Hint] [Quiz]  │
│                                          │                   │
├──────────────────────────────────────────┴───────────────────┤
│  Step 3/8: Wire IR Sensors  ████████████░░░░░░  Progress 38% │
└──────────────────────────────────────────────────────────────┘
```

- **3D Canvas:** Full remaining width/height. Dark gradient background (#1a1a2e → #16213e).
- **Chat Panel:** Fixed right sidebar, 320px wide, dark semi-transparent (#0f0f23 at 95% opacity). Scrollable message area. Input field at bottom.
- **Camera Preview:** Positioned bottom-left of 3D canvas, 200×150px, mirrored video with landmark overlay.
- **Step Progress:** Fixed bottom bar, full width, shows current step title and progress.
- **Gesture Guide:** Modal overlay showing gesture → action mapping, toggleable.

**Design direction:** Dark, clean, technical aesthetic. Think "premium dev tool" not "kids educational app". Accent color: electric blue (#00D4FF). Error: red (#FF4444). Success: green (#00FF88). Warning: amber (#FFB800).

---

## 10. Key Implementation Notes

### Performance
- Three.js: Keep total polygon count under 50K. Use `BoxGeometry` and `CylinderGeometry`, not loaded models.
- MediaPipe: If fps drops below 20, reduce hand detection to every other frame.
- Wires: Use `TubeGeometry` with 12 segments max per wire.
- Particles: Cap at 200 total particles scene-wide.
- Use `React.memo` on all 3D components that don't change every frame.

### Mouse/Keyboard Fallback
If hand tracking is unavailable (no camera, denied permission, or MediaPipe fails to load):
- Left click = select/grab component
- Drag = move component
- Click pin + click pin = create wire
- Right click = cancel action
- Show a banner: "Hand tracking unavailable. Using mouse controls."

### Error Handling
- Mistral API failure: Show cached/fallback AI response. Never let API errors block interaction.
- MediaPipe load failure: Fall back to mouse. Show notification.
- WebRTC camera denied: Fall back to mouse. Show notification.
- Rate limiting: Queue AI requests, debounce to max 1 request per 2 seconds.

### Accessibility
- All AI messages readable by screen readers
- Keyboard navigation for step controls
- Color-blind-safe error indicators (use shapes + colors, not colors alone)

---

## 11. Demo Script (3 Minutes)

**0:00 — Hook:**
> "University robotics labs are expensive, limited, and students burn real components. What if every student had an AI-powered lab in their browser?"

**0:20 — Hands Appear:**
> *[Raises hands]* "MediaPipe tracks my hands in real time. No headset needed."

**0:40 — Grab Arduino:**
> *[Pinches Arduino from tray, places on workbench — snaps into position]*
> "I'll start with the Arduino — the brain of our robot."

**1:00 — Wire IR Sensors:**
> *[Pinch-drags wires between IR sensor pins and Arduino pins]*
> AI: "Nice — red for power. Now connect the signal wire to D2."

**1:30 — AI Catches Mistake:**
> *[Connects LED without resistor]*
> AI: "🔥 STOP! Without a 220Ω resistor, that's 150mA through a 20mA LED!"
> *[LED flashes red, shakes]* "The AI caught it before I could fry a real component."

**2:00 — Fix and Complete:**
> *[Adds resistor, finishes remaining connections]*

**2:20 — Power On:**
> *[Connects battery — LED glows, particles flow through wires, motors spin, celebration particles burst]*
> AI: "🎉 YOUR ROBOT IS ALIVE!"

**2:40 — Close:**
> "LearnSpace. Mistral vision, function calling, structured output. Your hands. No lab required."

---

## 12. Success Criteria

- [ ] 3D workbench renders with all components visible in tray
- [ ] Hand tracking works — hands visible in 3D scene
- [ ] Can pinch-grab components from tray and place on workbench
- [ ] Can draw wires between pins by pinch-and-drag
- [ ] Circuit validation catches at least: missing resistor, short circuit, reversed polarity
- [ ] Mistral AI responds to every placement and wiring event with contextual teaching
- [ ] Mistral function calling triggers 3D highlights and animations
- [ ] Power-on sequence plays when circuit is complete (LED glow, particles, motor spin)
- [ ] Runs in Chrome on a standard laptop at 30+ fps
- [ ] Deployed to Vercel with working demo URL
- [ ] **All AI features use Mistral API exclusively — no other AI providers**
