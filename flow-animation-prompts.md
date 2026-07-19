# Análise final das imagens + Prompts de animação (Google Flow / Veo)

Pasta de origem: `C:\Users\2015g\Desktop\Imagens site pegasus`

## Status da checagem de marca

Todas as 4 imagens que tinham texto/logo indevido ("SAFE CONDOMÍNIOS" / "NEXUSCORE") foram regeneradas e conferidas — **limpas, sem marca errada**:

| Imagem | Status |
|---|---|
| Seção Vantagens do Modelo de Locação | ✅ corrigida |
| Grid Portaria Remota | ✅ corrigida |
| Grid Proteção Perimetral | ✅ corrigida |
| Grid Controle de Acesso Físico | ✅ corrigida |

**Item menor ainda em aberto (não bloqueante):** `Grid de Soluções Vigilância e Monitoramento.png` tem labels de UI em inglês na tela do monitor ("CAM 04 - LOBBY", "DETECTION", "MATCH 01"...). Não é marca errada, só idioma inconsistente com o resto do site em PT-BR. Pode usar assim mesmo — o prompt de animação abaixo já pede pra manter esse painel estático e legível, então não deve distorcer.

Sem imagem própria para o card "Comunicação Integrada" do grid — se quiser, gero um prompt de imagem pra essa depois.

---

## Regra geral para todas as animações

O Flow anima a partir da imagem como primeiro frame (**modo Image to Video**). Peça sempre câmera lenta e comedida — dolly/push-in/pan leve — nunca movimento de assunto complexo, principalmente nas imagens com texto de tela (Portaria Remota, Vigilância, Vantagens): texto pequeno tende a "tremer"/distorcer se a cena mexer demais perto dele. Gere 2–3 variações (seeds) por imagem e fique com a mais estável.

---

## 1. Hero Section → fundo do Hero

> Slow cinematic push-in toward the security camera in the foreground, its cyan status LED pulsing gently in a slow steady rhythm. Rack focus drifts subtly from the camera lens to the illuminated corridor behind it, where a faint silhouette walks past a lit window in the distance. City lights beyond twinkle softly. Cool blue-teal night color grade, shallow depth of field, smooth professional gimbal drift, no camera shake. Photorealistic, premium corporate security brand film. Seamless loop, 8 seconds, 16:9.

## 2. Seção Quem Somos → fundo animado da seção

> The glowing cyan shield pulses slowly like a heartbeat, its outline brightening and dimming in a steady rhythm. Circuit-board light trails animate outward from the shield toward the frame edges, as if data is being protected and distributed outward. Background bokeh dots drift with barely perceptible parallax. Completely static camera, no camera movement. Dark navy and cyan palette, ambient tech atmosphere. Seamless loop, 6 seconds, 16:9.

## 3. Seção Vantagens do Modelo de Locação → "Suporte Contínuo"

> Slow cinematic dolly-in from behind the technician toward the tablet in his hands. The abstract UI on the tablet subtly animates — the bar charts shift, the dial gauge needle moves, the 3D wireframe icon slowly rotates — as if live data is updating. In the background, the wall-mounted panel's icons softly glow in sequence, one at a time. Warm interior lighting contrasts with cool blue tech accents; city lights outside the window twinkle faintly. Shallow depth of field, realistic, understated corporate style, no dialogue. 8 seconds, loop-friendly, 16:9.

## 4. Grid — Portaria Remota

> Slow push-in toward the security operator from behind, keeping the six-tile monitor wall in sharp focus. Subtle live motion appears in one or two tiles — a faint figure crossing a lobby or corridor in the distance — while the other tiles stay static, selling a live-monitoring feel. The operator makes a small natural movement, slightly adjusting his headset or turning his head. Cool blue-white control-room lighting, realistic documentary style, minimal camera movement to keep the screens crisp. 8 seconds, 16:9.

## 5. Grid — Vigilância e Monitoramento (CFTV com IA)

> On the monitor, the people in the lobby feed continue walking naturally toward the camera; the facial-recognition bounding boxes track their movement smoothly in real time. Keep the data panel on the left completely static and legible — no distortion, no changing text. A subtle screen glow flicker sells an active live feed. Extremely slow, almost imperceptible push-in on the monitor. Faint reflections shimmer on the screen bezel. Realistic UI motion, cool blue interface glow, cinematic tech-thriller mood. 8 seconds, 16:9.

## 6. Grid — Controle de Acesso Físico

> Slow, low lateral tracking shot moving across the row of glass-and-steel turnstiles, as if walking past them. The cyan light strip on one turnstile pulses briefly as it senses a pass, its glass panels opening then closing again. Warm accent lighting on the reception wall glows steadily in the background; the marble reception desk stays in soft focus. Faint reflections ripple on the polished floor. Cinematic luxury lobby atmosphere, cool blue-black palette with warm gold accents, shallow depth of field. 8 seconds, 4:3 or 16:9.

## 7. Grid — Conectividade e Wi-Fi

> Light pulses travel rapidly along the fiber optic strands and network lines toward the central connector, as if data is flowing into the network in real time. The Wi-Fi signal rings on the left pulse outward one after another in soft waves. Glowing particles drift slowly through the scene. Very slow rotation/parallax on the background node network. Pure abstract tech visual, deep blue palette, no camera cuts. Seamless loop, 6 seconds, 16:9 or 1:1.

## 8. Grid — Proteção Perimetral

> Slow lateral tracking shot moving along the electric fence line, following the row of glowing blue-lit posts into the distance. A brief pulse of light runs along the fence wires suggesting active current, then settles back into a steady glow. Wind gently moves the grass and low plants at the base of the wall. Reflections shimmer faintly on the wet pavement. Moody blue-black night security atmosphere, cinematic, subtle motion only, no camera shake. 8 seconds, 16:9.

---

## Notas de uso no Flow

- Modo: **Image to Video** (usar a imagem como *ingredient*/frame inicial), não Text to Video puro.
- Duração: 8s cobre a maioria; para o Hero (fundo em loop) gere 2 clipes de 8s e corte em loop no editor se precisar de mais tempo.
- Se o resultado distorcer texto de tela, reduza a quantidade de movimento pedida (troque "slow push-in" por "static camera, only [elemento] animates").
- Depois de gerado, comprima os vídeos (H.264/WebM, ~2–4 Mbps) antes de usar como `<video>` de fundo no site, para não pesar o carregamento da Home.
