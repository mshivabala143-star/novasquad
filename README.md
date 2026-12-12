================================================================================

NOVASQUAD — AT&C LOSS LOCALIZATION & AI LOAD DIGITAL TWIN

================================================================================



1. PROJECT OVERVIEW

--------------------------------------------------------------------------------

nova_squad 3d is a software-first 3D Grid Digital Twin and AI Analytics platform 

engineered to detect Aggregate Technical & Commercial (AT&C) power losses, 

isolate multi-house electricity theft, and distinguish legitimate summer AC or 

EV charging surges from commercial theft—without requiring new hardware inside 

consumer homes (₹0 consumer CapEx).



Built around a realistic 5-street, 20-house residential feeder topology 

(Feeder DT-OD-402, 160 kVA — Patia Sub-Division, Odisha DISCOM context), the 

application pairs an interactive Three.js WebGL spatial environment with real-time 

physics-based energy reconciliation, dual-AI anomaly classification, and 

automated vigilance squad dispatch workflows.





2. PROBLEM STATEMENT & SOLUTION

--------------------------------------------------------------------------------

The Problem:

- Distribution companies (DISCOMs such as TPCODL, TPNODL, TPSODL, and TPWODL) 

  face 15%–22% AT&C losses driven by direct LT overhead hooking and smart meter 

  neutral/magnetic tampering.

- Conversely, during 43°C summer peaks or evening EV charging clusters, high 

  legitimate loads and voltage swings trigger false theft alarms in legacy 

  tabular MDMS/SCADA logs and cause distribution transformer (DT) burnouts.



Our Solution:

- Physics-Informed Energy Balance: Reconciles 15-minute DT output against the 

  sum of existing AMI smart meters while subtracting temperature-adjusted $I^2R$ 

  line losses across feeder branches:

    E_Theft(t) = E_DT(t) - Σ E_Meter,i(t) - I²R(T_amb, t)

- Dual-AI Separation Engine:

  * Model 1 (Isolation Forest): Pinpoints unbilled step-changes across 

    simultaneous suspect houses while ignoring metered summer AC spikes.

  * Model 2 (LSTM Autoencoder): Flags zero-current neutral cuts, OLTC 

    high-voltage swells (>250V), and Phase-R EV voltage sags.

- Interactive 3D Spatial Triage: Visualizes suspect houses, glowing ground 

  beacons, overhead hook cables, live ESP32-S3 OLED telemetry, and one-click 

  GPS vigilance dispatch.





3. KEY FEATURES

--------------------------------------------------------------------------------

[A] Interactive 5-Street, 20-House 3D Feeder Digital Twin (Three.js WebGL)

    - Detailed 160 kVA twin RCC H-pole Distribution Transformer (DT-OD-402) 

      with split-core R-Y-B-N CT clamps and a pole-mounted IP65 ESP32-S3 + 

      LoRaWAN Edge Gateway featuring a live updating 0.96" OLED display.

    - 20 interactive multi-story residences (H-01 to H-20) across 5 named 

      streets (St.1 Main Ave, St.2 North Temple Ln, St.3 South Canal Rd, 

      St.4 East Sector Cross, St.5 West Sub-Stn Ln) with exterior AMI smart 

      meters, spinning split-AC outdoor fan units, and animated 3-phase power 

      flow packets.

    - Quick camera presets (Colony Aerial, DT & ESP32, Suspect Cluster, Avenue 

      View) plus full mouse Orbit, Pan, and Zoom controls.



[B] 5 Real-Time AI Fault, Theft & Overload Scenarios

    - 01 • Balanced Grid: Normal 20-house load across all 5 streets (0% theft).

    - 02 • 3-House Hooking: Multi-street LT overhead bypass at H-04 (St.1), 

      H-11 (St.3), and H-18 (St.5) adding +10.15 kW unbilled load with 3D red 

      overhead hook cables and ground beacons.

    - 03 • 3-Meter Tamper: Neutral cut / magnetic tamper cluster at H-02, 

      H-09, and H-17 (+6.80 kW suppressed) flagged by LSTM Autoencoder.

    - 04 • Summer AC Surge: 14 split ACs + 253.4V high-voltage tap surge at 

      96.2% DT capacity—classified by AI as 0% theft (legitimate load).

    - 05 • Phase-R Overload: Evening EV & inductive clustering on St.2 & St.4 

      causing 204.2V R-phase sag and 28.6A neutral current stress.



[C] Dynamic Weather, Solar Time & Lighting Engine

    - Switch between Daylight, Golden Dusk, and Peak Night lighting, scrub 

      solar sun position (5:00 AM – 7:00 PM), and simulate Clear, Cloudy, 

      Monsoon Rain, Thunderstorm (with lightning flashes), and Morning Fog.



[D] Live Telemetry Inspector, 24h Waveform & Architecture Mindmap

    - Click any house or DT-OD-402 in 3D or via the street-filtered directory 

      to inspect live line voltage, phase currents, active power, and PF.

    - Real-time HTML5 Canvas 24-hour load profile plotting DT Output vs. 

      Billed Smart Meters + $I^2R$ and shading the unbilled theft gap.

    - Interactive 6-Branch System Mindmap, 5-Stage Telemetry Flowmap, and 

      DISCOM comparison matrix.





4. TECH STACK & ARCHITECTURE

--------------------------------------------------------------------------------

- 3D Rendering & Physics Visualization: Three.js (r128), OrbitControls, custom 

  procedural PBR bump/surface textures, GLSL sky shader, and HTML5 CanvasTexture

- UI & Styling: Tailwind CSS, Inter & JetBrains Mono typography

- Telemetry & Charts: Vanilla JavaScript (ES6+), HTML5 2D Canvas waveform engine

- Edge & AI Reference Stack: ESP32-S3 + ADS1115 ADC + Split-Core CTs, LoRaWAN / 

  MQTT, Isolation Forest + LSTM Autoencoder (validated on SGCC 42,372-meter 

  dataset + synthetic fault injection)

- Footprint: Zero-build, single-file HTML/CSS/JS deployment





5. HOW TO RUN & HACKATHON DEMO FLOW

--------------------------------------------------------------------------------

Setup:

  1. Open `nova_squad 3d.html.html` (or rename to `index.html`) directly in any 

     modern WebGL-enabled browser (Chrome, Edge, Firefox, Safari).

  2. Ensure an internet connection is active so Tailwind CSS, Google Fonts, and 

     Three.js CDN scripts load properly.



Recommended 90-Second Judge Demo Flow:

  1. Start on "01 • Balanced Grid" and click "DT & ESP32" in the camera bar to 

     show the IP65 ESP32-S3 edge unit and live OLED display on the pole.

  2. Switch to "02 • 3-House Hooking"—show how the 3D twin immediately jumps to 

     the suspect cluster, renders red overhead hooks at H-04, H-11, and H-18, 

     and shades the +10.15 kW theft gap on the 24h waveform below.

  3. Click "Dispatch Odisha Squad to 3 Suspect Houses" -> "Confirm Dispatch & 

     Clear Faults" to demonstrate closed-loop field enforcement.

  4. Switch to "04 • Summer AC Surge" to highlight how the dual-AI separates 

     legitimate 89.40 kW AC + 253.4V high-voltage stress from theft (0% false 

     accusations) and offers automated OLTC tap step-down control.

  5. Scroll down to walk judges through the 6-Branch Mindmap and 5-Stage Flowmap.





6. TEAM & IMPACT SUMMARY

--------------------------------------------------------------------------------

- Team: nova_squad

- Target Utilities: Odisha DISCOMs (TPCODL, TPNODL, TPSODL, TPWODL) & Indian 

  AMI Smart-Metered Feeders

- Projected Impact: 3%–5% AT&C commercial loss reduction per circle, <3.8% false 

  dispatch rate, and up to 25% reduction in summer transformer burnouts.

================================================================================
