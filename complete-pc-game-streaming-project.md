# Near-Real-Time PC Game Streaming — Complete Project

## Objective

Near-real-time PC game streaming with responsive controls and decent-quality video, including operation over extremely bandwidth-constrained mobile networks. The design combines FFmpeg hardware encoding, small fragmented MP4 output, immediate WebSocket delivery, browser-native decoding, configurable playback buffering, live WebGL upscaling, and touchscreen controls.

## Project components

1. `FiftyPktCmd.txt` — FFmpeg configuration for 50 ms fragmented MP4 output.
2. `ffserver-dumb.js` — Node.js HTTP/WebSocket server that forwards FFmpeg stdout chunks immediately in its default push mode.
3. `ffclient-aups2el.html` — the complete browser client, reproduced verbatim below.

## FFmpeg configuration

The supplied `FiftyPktCmd.txt` uses desktop capture at 60 FPS, 1920×1080 scaling, HEVC NVENC, low-latency tuning, no B-frames, no lookahead, and 50 ms fragmented MP4 output. The supplied profile targets 4 Mbps. That is a separate higher-bitrate configuration; it must be reduced to sustain a 200 kbps connection.

GPU encoder alternatives discussed for this project are NVIDIA `hevc_nvenc`, Intel `hevc_qsv`, and AMD `hevc_amf`.

## Server behavior

`ffserver-dumb.js` uses Node.js HTTP and `ws`. Its default mode is `push`: each FFmpeg stdout chunk is sent directly to the active WebSocket client without an application-level send queue, high/low water marks, or drain timer. A newly connected client replaces the previous client.

The optional `drop` mode discards chunks when `bufferedAmount` exceeds the configured threshold. This is experimental: dropping arbitrary bytes from a fragmented MP4 stream can corrupt the stream. The server exposes `/control/start`, `/control/stop`, `/control/restart`, and `/control/state`.

Install and launch:

```bash
npm install ws
node ffserver-dumb.js --port=7600
```

## Complete browser client

The HTML source below is the complete uploaded `ffclient-aups2el.html` file, included verbatim rather than summarized. It contains the WebSocket client, MP4Box incremental parsing, WebCodecs decoding, startup/jitter buffering, timestamp-paced playback, immediate mode, AUPS WebGL upscaling, color grading, profiles, fullscreen canvases, draggable touch controls, FFmpeg controls, source process supervisor, and diagnostics/logging.

## Important implementation distinction

The server's default push mode does not add an application-level transmission queue, but the browser still has a WebSocket byte buffer and a decoded-frame queue. Therefore, the overall system is not literally buffer-free. A 50 ms MP4 fragment duration also does not guarantee 50 ms end-to-end latency.

---

# `ffclient-aups2el.html` — Full Source

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>ffstream + AUPS</title>
<style>
  html,body{margin:0;height:100%;background:#f4f4f4;}
  body{display:flex;flex-direction:column;font-family:monospace;color:#222;}
  canvas{width:100%;max-height:220px;background:#000;object-fit:contain;display:block;}
  @media (orientation:landscape){ canvas{max-height:35vh;} }
  #vWrap:fullscreen, #aupsWrap:fullscreen{width:100%;height:100%;background:#000;overflow:hidden;}
  #vWrap:fullscreen canvas, #aupsWrap:fullscreen canvas{max-height:100%;height:100%;width:100%;object-fit:contain;}
  #vWrap:-webkit-full-screen, #aupsWrap:-webkit-full-screen{width:100%;height:100%;background:#000;overflow:hidden;}
  #vWrap:-webkit-full-screen canvas, #aupsWrap:-webkit-full-screen canvas{max-height:100%;height:100%;width:100%;object-fit:contain;}
  #bar{padding:6px 10px;font-size:12px;background:#e8e8e8;border-bottom:1px solid #ccc;display:flex;gap:16px;flex-wrap:wrap;}
  #bar span{opacity:.85;}
  .warn{color:#a60;}
  .bad{color:#c00;}
  .ok{color:#080;}
  #cmdPanel,#srcPanel{background:#fafafa;border-top:1px solid #ddd;padding:8px 10px;font-size:12px;display:flex;flex-direction:column;gap:8px;}
  #cmdPanel .row,#srcPanel .row{display:flex;gap:8px;flex-wrap:wrap;align-items:center;}
  #cmdPanel label,#srcPanel label{display:flex;flex-direction:column;gap:2px;color:#456;font-size:11px;}
  #ffCmd{
    width:100%;height:70px;resize:vertical;background:#fff;color:#222;
    border:1px solid #bbb;font-family:monospace;font-size:12px;padding:6px;
    box-sizing:border-box;white-space:pre;
  }
  #cmdPanel input[type=text],#cmdPanel input[type=number],#srcPanel input[type=text],#srcPanel input[type=number]{
    background:#fff;border:1px solid #bbb;color:#222;font-family:monospace;
    padding:6px 8px;border-radius:3px;font-size:13px;width:110px;
  }
  #cmdPanel button,#srcPanel button{
    background:#e0efe0;border:1px solid #9c9;color:#132;font-family:monospace;
    padding:8px 14px;border-radius:3px;font-size:13px;cursor:pointer;
  }
  #cmdPanel button:hover,#srcPanel button:hover{border-color:#4a4;}
  #cmdPanel button.stop,#srcPanel button.stop{background:#fde0d8;border-color:#c96;}
  #cmdPanel button.stop:hover,#srcPanel button.stop:hover{border-color:#c33;}
  #srcApiUrl{width:100%!important;box-sizing:border-box;}
  #logPanel{background:#fafafa;border-top:1px solid #ddd;padding:8px 10px;font-size:12px;display:flex;flex-direction:column;gap:6px;}
  #logPanel .row{display:flex;gap:8px;flex-wrap:wrap;align-items:center;}
  #logPanel button{
    background:#e0efe0;border:1px solid #9c9;color:#132;font-family:monospace;
    padding:6px 12px;border-radius:3px;font-size:12px;cursor:pointer;
  }
  #logArea{
    width:100%;height:200px;background:#fff;color:#333;
    border:1px solid #ccc;font-family:monospace;font-size:11px;padding:6px;
    box-sizing:border-box;white-space:pre-wrap;
  }
  #logSummary{
    background:#fff;color:#333;border:1px solid #ccc;font-family:monospace;
    font-size:11px;padding:6px;box-sizing:border-box;white-space:pre;
    line-height:1.5;
  }
  button{user-select:none;-webkit-user-select:none;-webkit-touch-callout:none;}

  /* ---- AUPS panel (ported from aups24.html, same control set) ---- */
  #aupsPanel{background:#fafafa;border-top:1px solid #ddd;padding:8px 10px;font-size:12px;display:flex;flex-direction:column;gap:8px;}
  #aupsPanel .row{display:flex;gap:10px;flex-wrap:wrap;align-items:center;}
  #aupsPanel label.ctl{display:flex;flex-direction:column;gap:2px;color:#456;font-size:11px;min-width:140px;}
  #aupsPanel label.ctl span{color:#07c;font-variant-numeric:tabular-nums;}
  #aupsPanel input[type=range]{width:100%;}
  #aupsPanel button{
    background:#e0efe0;border:1px solid #9c9;color:#132;font-family:monospace;
    padding:6px 12px;border-radius:3px;font-size:12px;cursor:pointer;
  }
  #aupsPanel button:hover{border-color:#4a4;}
</style>
</head>
<body>

<script src="https://cdn.jsdelivr.net/npm/mp4box@0.5.2/dist/mp4box.all.min.js"></script>

<div id="hostBar" style="padding:6px 10px;font-size:12px;background:#e8e8e8;border-bottom:1px solid #ccc;display:flex;gap:8px;align-items:center;flex-wrap:wrap;font-family:monospace;color:#222;">
  <label>server: <input id="wsHost" type="text" value="" placeholder="e.g. 100.121.250.119:7600" style="background:#fff;border:1px solid #bbb;color:#222;font-family:monospace;padding:4px 6px;border-radius:3px;width:220px;"></label>
  <button id="wsConnectBtn" style="background:#e0efe0;border:1px solid #9c9;color:#132;font-family:monospace;padding:4px 10px;border-radius:3px;cursor:pointer;">connect</button>
  <button id="fullscreenBtn" style="background:#e0efe0;border:1px solid #9c9;color:#132;font-family:monospace;padding:4px 10px;border-radius:3px;cursor:pointer;">fullscreen (source)</button>
  <label>buffer (ms): <input id="startDelayMs" type="number" value="2000" min="0" step="100" style="width:70px;background:#fff;border:1px solid #bbb;color:#222;font-family:monospace;padding:4px 6px;border-radius:3px;"></label>
  <label style="display:flex;align-items:center;gap:4px;cursor:pointer;"><input id="extraSmoothCb" type="checkbox" style="width:auto;"> extra smoothing</label>
  <label style="display:flex;align-items:center;gap:4px;cursor:pointer;"><input id="fps30Cb" type="checkbox" style="width:auto;"> 30fps mode</label>
  <label style="display:flex;align-items:center;gap:4px;cursor:pointer;"><input id="immediateCb" type="checkbox" style="width:auto;"> immediate mode</label>
  <label>max buffer (frames): <input id="maxBufferFrames" type="number" value="5" min="1" step="1" style="width:55px;background:#fff;border:1px solid #bbb;color:#222;font-family:monospace;padding:4px 6px;border-radius:3px;"></label>
</div>

<textarea id="evalField" placeholder="eval scratchpad (disabled -- add ?e=1 to URL to enable)" spellcheck="false" style="width:100%;box-sizing:border-box;height:80px;min-height:80px;resize:vertical;background:#1e1e1e;color:#9f9;border:1px solid #555;border-top:none;font-family:monospace;font-size:12px;padding:6px 8px;"></textarea>
<textarea id="notesField" placeholder="notes..." spellcheck="false" style="width:100%;box-sizing:border-box;height:80px;min-height:80px;resize:vertical;background:#fff;color:#222;border:1px solid #bbb;border-top:none;font-family:monospace;font-size:12px;padding:6px 8px;"></textarea>

<div style="background:#dde; color:#114; font-family:monospace; font-size:13px; font-weight:bold; padding:6px 8px; border-top:2px solid #669;">▶ source (unupscaled)</div>
<div id="vWrap" style="position:relative;">
<canvas id="v" width="1280" height="720"></canvas>
<div id="keysLayerSrc" style="position:absolute;top:0;left:0;width:100%;height:100%;pointer-events:none;"></div>
<button id="keysLockFloatBtnSrc" style="position:absolute;top:8px;right:8px;z-index:10;background:#e0efe0;border:1px solid #9c9;color:#132;font-family:monospace;padding:6px 10px;border-radius:50%;cursor:pointer;font-size:16px;pointer-events:auto;width:36px;height:36px;display:flex;align-items:center;justify-content:center;">🔒</button>
<button id="zoomInFloatBtnSrc" style="position:absolute;top:8px;right:52px;z-index:10;background:#e0efe0;border:1px solid #9c9;color:#132;font-family:monospace;padding:6px 10px;border-radius:50%;cursor:pointer;font-size:16px;pointer-events:auto;width:36px;height:36px;display:flex;align-items:center;justify-content:center;">+</button>
<button id="zoomOutFloatBtnSrc" style="position:absolute;top:8px;right:96px;z-index:10;background:#e0efe0;border:1px solid #9c9;color:#132;font-family:monospace;padding:6px 10px;border-radius:50%;cursor:pointer;font-size:16px;pointer-events:auto;width:36px;height:36px;display:flex;align-items:center;justify-content:center;">−</button>
</div>

<div style="background:#dde; color:#114; font-family:monospace; font-size:13px; font-weight:bold; padding:6px 8px; border-top:2px solid #669;display:flex;align-items:center;gap:8px;">
  <span>▶ AUPS upscaled</span>
  <button id="aupsFullscreenBtn" style="background:#e0efe0;border:1px solid #9c9;color:#132;font-family:monospace;padding:4px 10px;border-radius:3px;cursor:pointer;font-weight:normal;">fullscreen (upscaled)</button>
</div>
<div id="aupsWrap" style="position:relative;">
<canvas id="aupsOut"></canvas>
<div id="keysLayer" style="position:absolute;top:0;left:0;width:100%;height:100%;pointer-events:none;"></div>
<button id="keysLockFloatBtn" style="position:absolute;top:8px;right:8px;z-index:10;background:#e0efe0;border:1px solid #9c9;color:#132;font-family:monospace;padding:6px 10px;border-radius:50%;cursor:pointer;font-size:16px;pointer-events:auto;width:36px;height:36px;display:flex;align-items:center;justify-content:center;">🔒</button>
<button id="zoomInFloatBtn" style="position:absolute;top:8px;right:52px;z-index:10;background:#e0efe0;border:1px solid #9c9;color:#132;font-family:monospace;padding:6px 10px;border-radius:50%;cursor:pointer;font-size:16px;pointer-events:auto;width:36px;height:36px;display:flex;align-items:center;justify-content:center;">+</button>
<button id="zoomOutFloatBtn" style="position:absolute;top:8px;right:96px;z-index:10;background:#e0efe0;border:1px solid #9c9;color:#132;font-family:monospace;padding:6px 10px;border-radius:50%;cursor:pointer;font-size:16px;pointer-events:auto;width:36px;height:36px;display:flex;align-items:center;justify-content:center;">−</button>
</div>

<div id="bar">
  <span id="status">not connected</span>
  <span>frames painted: <b id="played">0</b></span>
  <span>frame queue: <b id="qlen">0</b></span>
  <span>bytes recv: <b id="bytesRecv">0</b></span>
  <span>speed: <b id="bytesRecvRate">0 KB/s</b></span>
</div>

<div id="cmdPanel">
  <div class="row">
    <label style="flex:1;">ffmpeg command
      <textarea id="ffCmd" spellcheck="false">ffmpeg -f gdigrab -framerate 30 -i desktop -c:v libx264 -preset ultrafast -tune zerolatency -crf 28 -g 8 -keyint_min 8 -sc_threshold 0 -an -movflags frag_keyframe+empty_moov+default_base_moof -f mp4 pipe:1</textarea>
    </label>
  </div>
  <div class="row">
    <label>profile: <select id="profileSelect" style="background:#fff;border:1px solid #bbb;color:#222;font-family:monospace;padding:6px 8px;border-radius:3px;font-size:13px;"><option value="">-- select --</option></select></label>
    <input id="profileNameInput" type="text" placeholder="profile name" style="width:140px;">
    <button id="btnProfileSave">Save profile</button>
    <button id="btnProfileDelete" class="stop">Delete</button>
  </div>
  <div class="row">
    <button id="btnStart">Start</button>
    <button id="btnStop" class="stop">Stop</button>
    <button id="btnRestart">Restart</button>
    <span id="ctrlMsg"></span>
  </div>
</div>

<div id="srcPanel">
  <div class="row">
    <label style="flex:1;">process-supervisor server URL
      <input id="srcApiUrl" type="text" spellcheck="false" placeholder="https://your-ngrok-url.ngrok-free.dev">
    </label>
  </div>
  <div class="row">
    <label style="flex:1;">source command
      <input id="srcCmdInput" type="text" spellcheck="false" placeholder="node zw">
    </label>
  </div>
  <div class="row">
    <button id="btnSrcStart">Start source</button>
    <button id="btnSrcStop" class="stop">Stop source</button>
    <button id="btnSrcRestart">Restart source</button>
    <button id="btnPageReload" type="button" title="Reloads this page (location.reload)">Reload page</button>
    <label style="flex-direction:row;align-items:center;gap:4px;">restart delay (ms)
      <input id="srcRestartDelayMs" type="number" min="0" step="100" style="width:80px;">
    </label>
    <span id="srcCtrlMsg"></span>
  </div>
  <div class="row">
    <button id="btnSrcRestartThenStart">Restart source + start</button>
    <label style="flex-direction:row;align-items:center;gap:4px;">restart/start delay (ms)
      <input id="srcRestartStartDelayMs" type="number" min="0" step="100" style="width:80px;">
    </label>
    <label style="flex-direction:row;align-items:center;gap:4px;">start x times
      <input id="srcStartRepeatCount" type="number" min="1" step="1" style="width:60px;">
    </label>
    <label style="flex-direction:row;align-items:center;gap:4px;">between-starts delay (ms)
      <input id="srcBetweenStartsDelayMs" type="number" min="0" step="100" style="width:80px;">
    </label>
    <label style="flex-direction:row;align-items:center;gap:4px;"><input type="checkbox" id="srcAutoUpxFullscreenCb"> upscale fullscreen on playback start</label>
  </div>
</div>

<div id="logPanel">
  <div class="row">
    <button id="btnLogDownload">Download logs</button>
    <button id="btnLogClear">Clear</button>
    <button id="btnLogToggle">Show full log</button>
  </div>
  <div id="logSummary"></div>
  <textarea id="logArea" readonly style="display:none;"></textarea>
</div>

<!-- ======================================================================
     AUPS UPSCALER -- ported from aups24.html's WebGL edge-aware shader
     (same uniforms/controls/export-import), re-driven off a rAF loop that
     samples the live #v canvas as its source texture every frame instead
     of a single static <img>. Old ffclientfnl upscaler overlay (kernel
     picker, CAS/anti-ring, color grading, keyboard/d-pad) is NOT ported --
     this is the new/only upscaler in this file.
     ====================================================================== -->
<div id="aupsPanel">
  <div class="row">
    <label style="display:flex;align-items:center;gap:4px;cursor:pointer;"><input type="checkbox" id="aupsEnabledCb" checked> AUPS upscale enabled</label>
    <label>scale
      <select id="aupsFactor" style="background:#fff;border:1px solid #bbb;color:#222;font-family:monospace;padding:6px 8px;border-radius:3px;font-size:12px;">
        <option value="2" selected>2x</option>
        <option value="4">4x (2 passes)</option>
      </select>
    </label>
    <label>profile: <select id="aupsProfileSelect" style="background:#fff;border:1px solid #bbb;color:#222;font-family:monospace;padding:6px 8px;border-radius:3px;font-size:12px;"><option value="">-- select --</option></select></label>
    <input id="aupsProfileNameInput" type="text" placeholder="profile name" style="width:140px;background:#fff;border:1px solid #bbb;color:#222;font-family:monospace;padding:6px 8px;border-radius:3px;">
    <button id="aupsProfileSave">Save</button>
    <button id="aupsProfileDelete">Delete</button>
    <button id="aupsExport">Export JSON</button>
    <button id="aupsImport">Import JSON</button>
    <input type="file" id="aupsImportFile" accept="application/json" style="display:none">
    <button id="aupsReset">Reset defaults</button>
  </div>
  <div class="row" style="gap:18px">
    <label class="ctl">Sharpen (pass 1) <span id="v-s0">0.95</span>
      <input type="range" id="aups-s0" min="-1" max="10" step="0.01" value="0.95"></label>
    <label class="ctl">Sharpen (last pass) <span id="v-s1">0.55</span>
      <input type="range" id="aups-s1" min="-1" max="10" step="0.01" value="0.55"></label>
    <label class="ctl">Edge sensitivity <span id="v-es">2.0</span>
      <input type="range" id="aups-es" min="0.1" max="20" step="0.05" value="2.0"></label>
    <label class="ctl" style="flex-direction:row;align-items:center;gap:6px;min-width:auto">
      <input type="checkbox" id="aups-rcas" style="width:auto">RCAS-style edge-adaptive</label>
  </div>
  <details open>
  <summary style="cursor:pointer;">Advanced</summary>
  <div class="row" style="gap:18px;margin-top:8px;">
    <label class="ctl">Ringing clamp <span id="v-rc">0.35</span>
      <input type="range" id="aups-rc" min="0.02" max="10" step="0.01" value="0.35"></label>
    <label class="ctl">Directional blend curve <span id="v-dc">1.0</span>
      <input type="range" id="aups-dc" min="0.1" max="20" step="0.05" value="1.0"></label>
    <label class="ctl">Gradient radius <span id="v-gr">2</span>
      <input type="range" id="aups-gr" min="1" max="10" step="1" value="2"></label>
    <label class="ctl">Bicubic mix (0=full effect, clamped at 1) <span id="v-bm">0.0</span>
      <input type="range" id="aups-bm" min="0" max="10" step="0.01" value="0.0"></label>
    <label class="ctl">Denoise strength (normal range 0–1) <span id="v-dn">0.0</span>
      <input type="range" id="aups-dn" min="0" max="10" step="0.01" value="0.0"></label>
    <label class="ctl">Denoise radius (px) <span id="v-dr">1.50</span>
      <input type="range" id="aups-dr" min="0.01" max="10" step="0.01" value="1.5"></label>
    <label class="ctl">Chroma denoise strength (normal range 0–1) <span id="v-cdn">0.0</span>
      <input type="range" id="aups-cdn" min="0" max="10" step="0.01" value="0.0"></label>
    <label class="ctl">Chroma sharpen reduction (normal range 0–1, inverts past 1) <span id="v-csm">0.0</span>
      <input type="range" id="aups-csm" min="0" max="10" step="0.01" value="0.0"></label>
    <label class="ctl">Sheen alpha <span id="v-gl">0.0</span>
      <input type="range" id="aups-gl" min="0" max="10" step="0.01" value="0.0"></label>
    <label class="ctl">Sheen smoothness (normal range 0–1) <span id="v-gs">0.5</span>
      <input type="range" id="aups-gs" min="0" max="10" step="0.01" value="0.5"></label>
    <label class="ctl">Sheen threshold (normal range 0–1) <span id="v-gt">0.65</span>
      <input type="range" id="aups-gt" min="0" max="10" step="0.01" value="0.65"></label>
    <label class="ctl">Detail synth amount <span id="v-ds">0.0</span>
      <input type="range" id="aups-ds" min="0" max="10" step="0.01" value="0.0"></label>
    <label class="ctl">Detail synth scale <span id="v-dsc">1.0</span>
      <input type="range" id="aups-dsc" min="0.25" max="10" step="0.05" value="1.0"></label>
    <label class="ctl" style="flex-direction:row;align-items:center;gap:6px;min-width:auto">
      <input type="checkbox" id="aups-selfSim" style="width:auto">Self-similarity detail (slower)</label>
  </div>
  </details>
  <details id="cg-details">
  <summary style="cursor:pointer;">Color grading</summary>
  <div class="row" style="gap:18px;margin-top:8px;">
    <label class="ctl" style="flex-direction:row;align-items:center;gap:6px;min-width:auto">
      <input type="checkbox" id="cg-enabled" style="width:auto">Color grading enabled</label>
    <button id="cg-reset" type="button">Reset all sliders</button>
  </div>
  <div class="row" style="gap:18px;margin-top:8px;">
    <label class="ctl">Brightness <span id="v-cg-brightness">100</span>
      <input type="range" id="cg-brightness" min="0" max="200" step="1" value="100"></label>
    <label class="ctl">Contrast <span id="v-cg-contrast">100</span>
      <input type="range" id="cg-contrast" min="0" max="200" step="1" value="100"></label>
    <label class="ctl">Saturation <span id="v-cg-saturation">100</span>
      <input type="range" id="cg-saturation" min="0" max="200" step="1" value="100"></label>
    <label class="ctl">Hue <span id="v-cg-hue">0</span>
      <input type="range" id="cg-hue" min="-180" max="180" step="1" value="0"></label>
  </div>
  </details>
  <div style="font-size:11px;color:#888;">AUPS render: <span id="aupsTime">—</span></div>
</div>

<div id="keysPanel" style="background:#fafafa;border-top:1px solid #ddd;padding:8px 10px;font-size:12px;display:flex;flex-direction:column;gap:8px;">
  <div class="row" style="display:flex;gap:8px;flex-wrap:wrap;align-items:center;">
    <label style="display:flex;align-items:center;gap:4px;cursor:pointer;"><input type="checkbox" id="keysEnabledCb" checked> keys enabled</label>
    <label style="display:flex;align-items:center;gap:4px;cursor:pointer;"><input type="checkbox" id="keysUnlockedCb"> unlock (drag to reposition)</label>
    <label style="display:flex;flex-direction:column;gap:2px;color:#456;font-size:11px;">reference canvas W×H
      <span style="display:flex;gap:4px;">
        <input type="number" id="keysRefW" value="2560" min="1" style="width:70px;background:#fff;border:1px solid #bbb;color:#222;font-family:monospace;padding:6px 8px;border-radius:3px;font-size:12px;">
        <input type="number" id="keysRefH" value="1080" min="1" style="width:70px;background:#fff;border:1px solid #bbb;color:#222;font-family:monospace;padding:6px 8px;border-radius:3px;font-size:12px;">
      </span>
    </label>
    <button id="keysClearAll" style="background:#fde0d8;border:1px solid #c96;color:#132;font-family:monospace;padding:6px 12px;border-radius:3px;font-size:12px;cursor:pointer;">Delete all keys</button>
    <span id="keysCount" style="color:#666;"></span>
  </div>
  <div class="row" style="display:flex;flex-direction:column;gap:6px;">
    <label style="color:#456;font-size:11px;">Paste key layout text, then Import (appends to existing keys; use "Delete all keys" first to replace)
      <textarea id="keysImportText" spellcheck="false" placeholder="641 325&#10;2 0.3 180 #00000F&#10;http://host/2/down&#10;http://host/2/up&#10;&#10;..." style="width:100%;height:90px;resize:vertical;background:#fff;color:#222;border:1px solid #bbb;font-family:monospace;font-size:11px;padding:6px;box-sizing:border-box;margin-top:4px;"></textarea>
    </label>
    <div style="display:flex;gap:8px;">
      <button id="keysImportBtn" style="background:#e0efe0;border:1px solid #9c9;color:#132;font-family:monospace;padding:6px 12px;border-radius:3px;font-size:12px;cursor:pointer;">Import</button>
      <span id="keysImportMsg" style="color:#666;"></span>
    </div>
  </div>
  <div id="keysList" style="display:flex;flex-direction:column;gap:2px;max-height:160px;overflow:auto;font-size:11px;"></div>
</div>

<script>
(function(){
  const v = document.getElementById('v');
  const statusEl = document.getElementById('status');
  const qlenEl = document.getElementById('qlen');
  const playedEl = document.getElementById('played');
  const bytesRecvEl = document.getElementById('bytesRecv');
  const logArea = document.getElementById('logArea');
  const logSummary = document.getElementById('logSummary');
  const btnLogDownload = document.getElementById('btnLogDownload');
  const btnLogClear = document.getElementById('btnLogClear');
  const btnLogToggle = document.getElementById('btnLogToggle');

  if (typeof VideoDecoder === 'undefined') {
    const msg = 'WebCodecs (VideoDecoder) is not supported in this browser -- playback cannot start.';
    addLog(msg, 'bad');
    setStatus(msg, 'bad');
    throw new Error(msg);
  }

  const canvas = v;
  const ctx = canvas.getContext('2d');

  // ---- logging ----
  // Full history (up to LOG_CAP) is kept in memory only -- addLog no longer
  // writes into the DOM textarea on every call, since that was the perf
  // hit (unbounded reflow on a growing <textarea> on every log line).
  // logArea is populated from logLines just once, when the user opens it
  // via "Show full log". A separate 3-line #logSummary is kept cheaply
  // updated instead, for glanceable status without touching the big DOM.
  let logLines = [];
  const LOG_CAP = 5000;
  let logAreaOpen = false;

  // The "important stuff" lines, updated in place (not appended).
  let summaryBytesRecv = '0';
  let summaryBufferStatus = 'ws byte buffer: idle';
  let summarySourceStatus = 'source: unknown (not checked yet)';
  let summaryLast = '(no events yet)';
  function renderSummary() {
    logSummary.textContent =
      'bytes received: ' + summaryBytesRecv + '\n' +
      summaryBufferStatus + '\n' +
      summarySourceStatus + '\n' +
      'last: ' + summaryLast;
  }
  renderSummary();

  function addLog(text, cls) {
    const line = '[' + new Date().toISOString().split('T')[1].replace('Z','') + '] ' + text;
    logLines.push(line);
    if (logLines.length > LOG_CAP) logLines.shift();
    summaryLast = line;
    renderSummary();
    if (logAreaOpen) {
      logArea.value += line + '\n';
      logArea.scrollTop = logArea.scrollHeight;
    }
  }
  function setStatus(text, cls) {
    statusEl.textContent = text;
    statusEl.className = cls || '';
    addLog(text, cls);
  }
  btnLogClear.addEventListener('click', () => {
    logLines.length = 0;
    logArea.value = '';
    summaryLast = '(cleared)';
    renderSummary();
  });
  btnLogToggle.addEventListener('click', () => {
    logAreaOpen = !logAreaOpen;
    if (logAreaOpen) {
      logArea.value = logLines.join('\n') + '\n';
      logArea.scrollTop = logArea.scrollHeight;
      logArea.style.display = '';
      btnLogToggle.textContent = 'Hide full log';
    } else {
      logArea.style.display = 'none';
      btnLogToggle.textContent = 'Show full log';
    }
  });
  btnLogDownload.addEventListener('click', () => {
    const blob = new Blob([logLines.join('\n')], { type: 'text/plain' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = 'ffstream-log-' + Date.now() + '.txt';
    document.body.appendChild(a); a.click(); a.remove();
    setTimeout(() => URL.revokeObjectURL(url), 1000);
  });

  // ---- WebCodecs playback pipeline ----
  // Single continuous stream, not discrete segment files: one long-lived
  // MP4Box instance that bytes get appended to as they arrive over the WS.
  // moov (with empty_moov, essentially just ftyp+moov box headers) shows up
  // once at the very start of the ffmpeg output; every keyframe interval
  // after that is a moof+mdat pair, appended into the SAME MP4Box instance
  // via appendBuffer() rather than parsed as a standalone file each time.
  // This runs on the main thread (no demux worker) -- see conversation
  // notes: a worker made sense for zwc.html's one-full-file-parse-per-
  // segment model, but here each appendBuffer() call is cheap (the header
  // was already parsed once), so there's no per-chunk stall worth moving
  // off-thread for a v1.
  let decoder = null;
  let decoderConfigured = false;
  const frameQueue = [];
  let started = false;
  // Jitter buffer: decoded frames land in frameQueue the moment they come
  // out of the decoder (see decoder output callback below), REGARDLESS of
  // whether playback has "started" -- so this gate isn't just delaying the
  // first paint, it's letting frameQueue fill up as a real buffer first.
  // Gate is time-based (startDelayMs directly), not frame-count based --
  // frame count only makes sense once you know fps, which for a live
  // gdigrab capture isn't reliable up front. firstFrameArrivalTime is set
  // the moment the FIRST decoded frame lands in the queue, and playback
  // starts once startDelayMs (configurable, default 2000ms) has elapsed
  // since then. After that, paintLoop only ever reads frameQueue -- it has
  // no dependency on WS state -- so if the socket stalls or drops, playback
  // keeps draining whatever's buffered instead of freezing immediately.
  let firstFrameArrivalTime = null;
  let playedCount = 0;
  let bytesRecvTotal = 0;
  let netConnectedSince = null;

  // ---- throughput tracking (instant + smoothed KB/s) ----
  // bytesRecvTotal already increments once per ws.onmessage (see below),
  // so this only adds a periodic diff/EMA calc off that single counter --
  // no extra per-message work, can't affect the hot path or pacing.
  const bytesRecvRateEl = document.getElementById('bytesRecvRate');
  let rateLastBytes = 0;
  let rateLastTime = performance.now();
  let rateEmaKBs = 0;          // exponential moving average, smooths jitter
  const RATE_INTERVAL_MS = 500;
  const RATE_EMA_ALPHA = 0.35; // higher = more responsive, lower = smoother
  function formatRate(kbs) {
    if (kbs >= 1024) return (kbs / 1024).toFixed(2) + ' MB/s';
    return kbs.toFixed(1) + ' KB/s';
  }
  setInterval(() => {
    const now = performance.now();
    const dt = (now - rateLastTime) / 1000;
    if (dt <= 0) return;
    const dBytes = bytesRecvTotal - rateLastBytes;
    const instantKBs = (dBytes / 1024) / dt;
    // EMA is fed instantKBs every tick (including 0 when stalled), so it
    // naturally decays toward 0 instead of sticking at a stale value.
    rateEmaKBs = (RATE_EMA_ALPHA * instantKBs) + ((1 - RATE_EMA_ALPHA) * rateEmaKBs);
    rateLastBytes = bytesRecvTotal;
    rateLastTime = now;
    if (bytesRecvRateEl) {
      bytesRecvRateEl.textContent = formatRate(instantKBs) + ' (avg ' + formatRate(rateEmaKBs) + ')';
    }
  }, RATE_INTERVAL_MS);


  // ---- presentation-timestamp-paced playback ----
  // The earlier version paced painting off a synthetic fixed clock
  // (paintStartTime + frameCount * assumedIntervalMs), completely decoupled
  // from when frames actually decode. Any hiccup in network/decode timing
  // caused the queue to run dry against that fixed schedule (a visible
  // hold), then refill in a burst that got drained too fast relative to
  // it -- textbook stutter. Real players avoid this by pacing against each
  // frame's own presentation timestamp (frame.timestamp, in microseconds,
  // carried through from the EncodedVideoChunk's timestamp) rather than a
  // guessed constant frame rate. mediaStartPtsUs/wallClockStartMs anchor
  // "frame at PTS X should be painted X-after-the-first-frame's-PTS,
  // measured in real wall-clock time" -- this self-corrects for whatever
  // the actual capture cadence is, including jitter, without needing fps
  // to be known or constant.
  let mediaStartPtsUs = null;   // PTS (us) of the first frame ever painted
  let wallClockStartMs = null;  // performance.now() at the moment that first frame was painted

  const mp4box = MP4Box.createFile();
  let fileStartOffset = 0; // running byte offset -- required by mp4box for incremental appendBuffer calls
  let trackId = null;
  let mp4boxStarted = false;

  mp4box.onError = (err) => {
    addLog('mp4box error: ' + err, 'bad');
  };

  mp4box.onReady = (info) => {
    const track = info.videoTracks[0];
    if (!track) {
      addLog('mp4box onReady: no video track', 'bad');
      return;
    }
    trackId = track.id;
    const trak = mp4box.getTrackById(track.id);
    const entry = trak.mdia.minf.stbl.stsd.entries[0];
    const isAv1 = track.codec.startsWith('av01');
    let description;
    if (!isAv1) {
      const box = entry.avcC || entry.hvcC;
      if (!box) {
        addLog('mp4box onReady: no avcC/hvcC box, entry type=' + entry.type, 'bad');
        return;
      }
      const stream = new DataStream(undefined, 0, DataStream.BIG_ENDIAN);
      box.write(stream);
      description = new Uint8Array(stream.buffer, 8);
    }

    decoder = new VideoDecoder({
      output: (frame) => {
        if (firstFrameArrivalTime === null) firstFrameArrivalTime = performance.now();
        const is30fps = document.getElementById('fps30Cb') && document.getElementById('fps30Cb').checked;
        if (is30fps) {
          // duplicate frame right at decoder output so frameQueue/pacing logic
          // downstream sees a 60fps-shaped stream, same as the working 60fps path.
          // half-interval PTS offset so the two copies don't share a timestamp.
          const halfIntervalUs = (frame.duration || 33333) / 2;
          frameQueue.push(new VideoFrame(frame, { timestamp: frame.timestamp }));
          frameQueue.push(new VideoFrame(frame, { timestamp: frame.timestamp + halfIntervalUs }));
          frame.close();
        } else {
          frameQueue.push(frame);
        }
      },
      error: (err) => addLog('decoder ERROR: ' + err.message, 'bad')
    });
    decoder.configure({
      codec: track.codec,
      codedWidth: track.video.width,
      codedHeight: track.video.height,
      description
    });
    decoderConfigured = true;
    canvas.width = track.video.width;
    canvas.height = track.video.height;

    addLog('decoder configured, codec=' + track.codec + ' ' + track.video.width + 'x' + track.video.height, 'ok');

    mp4box.setExtractionOptions(track.id, null, { nbSamples: Infinity });
    mp4box.start();
    mp4boxStarted = true;
  };

  mp4box.onSamples = (track_id, ref, samples) => {
    const _t0 = performance.now();
    for (const sample of samples) {
      const chunkData = sample.data.buffer.slice(
        sample.data.byteOffset, sample.data.byteOffset + sample.data.byteLength
      );
      try {
        const _d0 = performance.now();
        decoder.decode(new EncodedVideoChunk({
          type: sample.is_sync ? 'key' : 'delta',
          timestamp: (sample.cts * 1_000_000) / sample.timescale,
          duration: (sample.duration * 1_000_000) / sample.timescale,
          data: chunkData
        }));
        const _dMs = performance.now() - _d0;
        if (_dMs > 100) addLog('decode() call took ' + _dMs.toFixed(0) + 'ms (sync='+sample.is_sync+')', 'warn');
      } catch (e) {
        addLog('decode() threw: ' + e.message, 'bad');
      }
    }
    const _totalMs = performance.now() - _t0;
    if (_totalMs > 100) addLog('onSamples batch (' + samples.length + ' samples) took ' + _totalMs.toFixed(0) + 'ms', 'warn');
  };

  function feedBytes(arrayBuffer) {
    arrayBuffer.fileStart = fileStartOffset;
    fileStartOffset += arrayBuffer.byteLength;
    try {
      const _a0 = performance.now();
      mp4box.appendBuffer(arrayBuffer);
      const _aMs = performance.now() - _a0;
      if (_aMs > 100) addLog('appendBuffer took ' + _aMs.toFixed(0) + 'ms (fileStart=' + arrayBuffer.fileStart + ')', 'warn');
    } catch (e) {
      addLog('appendBuffer threw: ' + e.message, 'bad');
    }
  }

  function paintLoop() {
    const immediateMode = document.getElementById('immediateCb') && document.getElementById('immediateCb').checked;
    if (!started) {
      let startDelayMs = immediateMode ? 0 : Math.max(0, parseInt(document.getElementById('startDelayMs').value, 10) || 0);
      const extraSmoothStart = !immediateMode && document.getElementById('extraSmoothCb') && document.getElementById('extraSmoothCb').checked;
      if (extraSmoothStart) startDelayMs = Math.max(startDelayMs, 4000);
      if (firstFrameArrivalTime !== null && performance.now() - firstFrameArrivalTime >= startDelayMs) {
        started = true;
        setStatus('playback started', 'ok');
      } else {
        requestAnimationFrame(paintLoop);
        return;
      }
    }

    // Immediate mode: hard-cap the queue to maxBufferFrames by dropping the
    // oldest frames outright, instead of the speed-ramp catch-up below.
    // This trades smoothness for latency -- queue depth is kept at/under
    // the cap every tick rather than allowed to swell and be eased down.
    if (immediateMode) {
      const maxBuf = Math.max(1, parseInt(document.getElementById('maxBufferFrames').value, 10) || 5);
      while (frameQueue.length > maxBuf) {
        frameQueue.shift().close();
      }
    }

    // Last-resort drop if decode has raced far ahead of paint (e.g. tab
    // was backgrounded). At steady state this never gets close to 300 --
    // it's purely a memory-bound safety valve, unrelated to the speed-ramp
    // catch-up logic below.
    while (frameQueue.length > 300) {
      frameQueue.shift().close();
    }

    // Pace against each frame's own PTS rather than a fixed/guessed
    // interval, but scale playback speed based on queue depth so that
    // *steadily* falling behind (not just one-off bursts) gets continuously
    // corrected instead of producing a single skip-ahead that just refills
    // right after. The bigger the backlog, the faster we play through it;
    // once it drains back down, speed eases back to normal. This burns
    // through backlog by watching frames slightly faster rather than
    // jumping/dropping, so it stays smooth instead of visibly hitching.
    if (frameQueue.length > 0) {
      const next = frameQueue[0];
      if (mediaStartPtsUs === null) {
        mediaStartPtsUs = next.timestamp;
        wallClockStartMs = performance.now();
      }

      // Speed ramps: under 10 queued, play normal. 10-40, ramp linearly up
      // to 1.5x. Above 40, cap at 1.5x (any faster starts looking choppy
      // rather than just "brisk"). Tune these numbers against what you see
      // in qlen during testing.
      // "extra smoothing" checkbox raises these thresholds so the queue is
      // allowed to hold more frames as slack before the ramp kicks in --
      // trades a bit more latency for absorbing periodic burst/hiccups
      // (e.g. at keyframe/fragment boundaries) without a visible freeze.
      const extraSmooth = document.getElementById('extraSmoothCb') && document.getElementById('extraSmoothCb').checked;
      const is30fps = document.getElementById('fps30Cb') && document.getElementById('fps30Cb').checked;
      const fpsDiv = is30fps ? 2 : 1; // 30fps mode: same real-time buffer depth as 60fps, so halve frame-count thresholds
      const qlen = frameQueue.length;
      const RAMP_START = (extraSmooth ? 30 : 10) / fpsDiv;
      const RAMP_END = (extraSmooth ? 90 : 40) / fpsDiv;
      const MAX_SPEED = 1.5;
      let speed = 1.0;
      if (qlen > RAMP_START) {
        const t = Math.min(1, (qlen - RAMP_START) / (RAMP_END - RAMP_START));
        speed = 1.0 + t * (MAX_SPEED - 1.0);
      }

      // targetWallClockMs is computed the same way as before (anchor +
      // PTS offset), but we advance the anchor each tick by
      // (elapsed * speed) instead of leaving it fixed -- effectively
      // playing the PTS clock faster than real time while catching up.
      const nowMs = performance.now();
      const targetWallClockMs = wallClockStartMs + (next.timestamp - mediaStartPtsUs) / 1000;
      if (nowMs >= targetWallClockMs) {
        frameQueue.shift();
        ctx.drawImage(next, 0, 0, canvas.width, canvas.height);
        next.close();
        playedCount++;
        playedEl.textContent = playedCount;
        qlenEl.textContent = frameQueue.length;
      } else if (speed > 1.0) {
        // Behind schedule: pull the anchor forward by the extra fraction of
        // this tick's elapsed time, so targetWallClockMs for the *next*
        // frame arrives sooner -- i.e. we're consuming PTS faster than 1:1.
        const dtMs = nowMs - (paintLoop._lastTick || nowMs);
        wallClockStartMs -= dtMs * (speed - 1.0);
      }
      paintLoop._lastTick = nowMs;
      // else: not this frame's time yet and queue isn't deep -- hold the
      // current picture and check again next rAF tick.
    }

    requestAnimationFrame(paintLoop);
  }
  paintLoop();

  // ---- single WebSocket connection, raw bytes straight into MP4Box ----
  // Same generation-counter pattern as zwc.html: guards against a duplicate
  // connect() ever running two live sockets at once. The SERVER also
  // enforces one-client-only (evicts on new connection), so this is a
  // belt-and-suspenders client-side guard, not the primary mechanism.
  let activeWs = null;
  let connectGeneration = 0;

  // ---- simple in-memory buffer: WS just pushes here, a drain loop feeds
  // mp4box separately, so a momentary decode/parse stall doesn't block the
  // WS callback -- it just piles up here and drains naturally once whatever
  // was slow catches up. ----
  const wsByteBuffer = [];
  let lastReportedBufDepth = -1;
  function drainWsByteBuffer() {
    while (wsByteBuffer.length > 0) {
      feedBytes(wsByteBuffer.shift());
    }
    if (lastReportedBufDepth !== 0) {
      summaryBufferStatus = 'ws byte buffer: 0 pending (drained ok)';
      renderSummary();
      lastReportedBufDepth = 0;
    }
    requestAnimationFrame(drainWsByteBuffer);
  }
  drainWsByteBuffer();

  function connect() {
    if (activeWs) {
      const old = activeWs;
      activeWs = null;
      old.onclose = null;
      old.onerror = null;
      old.onmessage = null;
      try { old.close(); } catch (e) {}
    }

    const myGeneration = ++connectGeneration;
    const host = wsHostInput.value.trim() || location.host;
    const ws = new WebSocket('ws://' + host + '/');
    ws.binaryType = 'arraybuffer';
    activeWs = ws;

    ws.onopen = () => {
      if (myGeneration !== connectGeneration) return;
      setStatus('connected, waiting for stream...', 'ok');
      netConnectedSince = performance.now();
    };

    ws.onmessage = (ev) => {
      if (myGeneration !== connectGeneration) return;
      const arrayBuffer = ev.data;
      if (!arrayBuffer.byteLength) return;
      bytesRecvTotal += arrayBuffer.byteLength;
      bytesRecvEl.textContent = bytesRecvTotal;
      summaryBytesRecv = String(bytesRecvTotal);
      wsByteBuffer.push(arrayBuffer);
      if (wsByteBuffer.length > 1) {
        summaryBufferStatus = 'ws byte buffer: ' + wsByteBuffer.length + ' pending';
      }
      renderSummary();
    };

    ws.onclose = () => {
      if (myGeneration !== connectGeneration) return;
      activeWs = null;
      netConnectedSince = null;
      setStatus('disconnected, retrying in 1s...', 'warn');
      setTimeout(connect, 1000);
    };
    ws.onerror = () => {
      setStatus('websocket error', 'bad');
    };
  }

  const WS_HOST_KEY = 'ffstream_wsHost';
  const wsHostInput = document.getElementById('wsHost');
  wsHostInput.value = localStorage.getItem(WS_HOST_KEY) || '100.121.250.119:7600';
  document.getElementById('wsConnectBtn').addEventListener('click', () => {
    localStorage.setItem(WS_HOST_KEY, wsHostInput.value.trim());
    connect();
  });
  connect();

  const START_DELAY_KEY = 'ffstream_startDelayMs';
  const startDelayMsInput = document.getElementById('startDelayMs');
  const savedStartDelayMs = localStorage.getItem(START_DELAY_KEY);
  if (savedStartDelayMs !== null) startDelayMsInput.value = savedStartDelayMs;
  startDelayMsInput.addEventListener('change', () => {
    localStorage.setItem(START_DELAY_KEY, startDelayMsInput.value);
  });

  const EXTRA_SMOOTH_KEY = 'ffstream_extraSmoothCb';
  const extraSmoothCbEl = document.getElementById('extraSmoothCb');
  extraSmoothCbEl.checked = localStorage.getItem(EXTRA_SMOOTH_KEY) === '1';
  extraSmoothCbEl.addEventListener('change', () => {
    localStorage.setItem(EXTRA_SMOOTH_KEY, extraSmoothCbEl.checked ? '1' : '0');
  });
  const IMMEDIATE_KEY = 'ffstream_immediateCb';
  const immediateCbEl = document.getElementById('immediateCb');
  immediateCbEl.checked = localStorage.getItem(IMMEDIATE_KEY) === '1';
  immediateCbEl.addEventListener('change', () => {
    localStorage.setItem(IMMEDIATE_KEY, immediateCbEl.checked ? '1' : '0');
  });
  const MAX_BUFFER_KEY = 'ffstream_maxBufferFrames';
  const maxBufferFramesEl = document.getElementById('maxBufferFrames');
  const savedMaxBuffer = localStorage.getItem(MAX_BUFFER_KEY);
  if (savedMaxBuffer !== null) maxBufferFramesEl.value = savedMaxBuffer;
  maxBufferFramesEl.addEventListener('change', () => {
    localStorage.setItem(MAX_BUFFER_KEY, maxBufferFramesEl.value);
  });

  const FPS30_KEY = 'ffstream_fps30Cb';
  const fps30CbEl = document.getElementById('fps30Cb');
  fps30CbEl.checked = localStorage.getItem(FPS30_KEY) === '1';
  fps30CbEl.addEventListener('change', () => {
    localStorage.setItem(FPS30_KEY, fps30CbEl.checked ? '1' : '0');
  });

  // ---- ffmpeg start/stop/restart controls ----
  const ffCmdInput = document.getElementById('ffCmd');
  const ctrlMsg = document.getElementById('ctrlMsg');
  const FF_CMD_KEY = 'ffstream_cmd';
  const savedCmd = localStorage.getItem(FF_CMD_KEY);
  if (savedCmd) ffCmdInput.value = savedCmd;

  async function postControl(path, body) {
    const host = wsHostInput.value.trim() || location.host;
    ctrlMsg.textContent = '...';
    try {
      const res = await fetch('http://' + host + path, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(body || {})
      });
      const data = await res.json();
      ctrlMsg.textContent = res.ok ? (data.message || 'ok') : ('error: ' + (data.error || res.status));
      addLog(path + ' -> ' + (data.message || data.error || res.status));
    } catch (e) {
      ctrlMsg.textContent = 'request failed: ' + e.message;
      addLog(path + ' failed: ' + e.message, 'bad');
    }
    setTimeout(() => { ctrlMsg.textContent = ''; }, 4000);
  }

  document.getElementById('btnStart').addEventListener('click', () => {
    const cmd = ffCmdInput.value.trim();
    localStorage.setItem(FF_CMD_KEY, cmd);
    postControl('/control/start', { cmd });
  });
  document.getElementById('btnStop').addEventListener('click', () => {
    postControl('/control/stop', {});
  });
  document.getElementById('btnRestart').addEventListener('click', () => {
    const cmd = ffCmdInput.value.trim();
    localStorage.setItem(FF_CMD_KEY, cmd);
    postControl('/control/restart', { cmd });
  });

  // ---- process-supervisor "source" controls (separate server, separate
  // panel from the ffmpeg /control/* one above -- that one is untouched).
  // Talks to a node-ws-style process-supervisor server (proc/new,
  // proc/:id/start, proc/:id/stop -- same API shape as procmgr.html).
  // Server URL, source command, and restart delay are all configurable
  // and persisted to localStorage like everything else on this page. ----
  const SRC_API_KEY = 'ffstream_srcApiUrl';
  const SRC_CMD_KEY = 'ffstream_srcCmd';
  const SRC_RESTART_DELAY_KEY = 'ffstream_srcRestartDelayMs';
  const SRC_API_HEADERS = { 'ngrok-skip-browser-warning': 'true' };

  const srcApiUrlInput = document.getElementById('srcApiUrl');
  const srcCmdInput = document.getElementById('srcCmdInput');
  const srcRestartDelayInput = document.getElementById('srcRestartDelayMs');
  const srcCtrlMsg = document.getElementById('srcCtrlMsg');

  srcApiUrlInput.value = localStorage.getItem(SRC_API_KEY) || 'https://roselyn-nonfeeble-vanessa.ngrok-free.dev';
  srcApiUrlInput.addEventListener('change', () => {
    localStorage.setItem(SRC_API_KEY, srcApiUrlInput.value.trim().replace(/\/$/, ''));
  });

  srcCmdInput.value = localStorage.getItem(SRC_CMD_KEY) || 'node zw';
  srcCmdInput.addEventListener('change', () => {
    localStorage.setItem(SRC_CMD_KEY, srcCmdInput.value.trim());
  });
  function srcCmd() {
    return srcCmdInput.value.trim();
  }

  srcRestartDelayInput.value = localStorage.getItem(SRC_RESTART_DELAY_KEY) || '2000';
  srcRestartDelayInput.addEventListener('change', () => {
    localStorage.setItem(SRC_RESTART_DELAY_KEY, srcRestartDelayInput.value);
  });

  const SRC_RESTART_START_DELAY_KEY = 'ffstream_srcRestartStartDelayMs';
  const SRC_START_REPEAT_KEY = 'ffstream_srcStartRepeatCount';
  const srcRestartStartDelayInput = document.getElementById('srcRestartStartDelayMs');
  const srcStartRepeatInput = document.getElementById('srcStartRepeatCount');

  srcRestartStartDelayInput.value = localStorage.getItem(SRC_RESTART_START_DELAY_KEY) || '2000';
  srcRestartStartDelayInput.addEventListener('change', () => {
    localStorage.setItem(SRC_RESTART_START_DELAY_KEY, srcRestartStartDelayInput.value);
  });

  srcStartRepeatInput.value = localStorage.getItem(SRC_START_REPEAT_KEY) || '1';
  srcStartRepeatInput.addEventListener('change', () => {
    localStorage.setItem(SRC_START_REPEAT_KEY, srcStartRepeatInput.value);
  });

  const SRC_BETWEEN_STARTS_DELAY_KEY = 'ffstream_srcBetweenStartsDelayMs';
  const srcBetweenStartsDelayInput = document.getElementById('srcBetweenStartsDelayMs');
  srcBetweenStartsDelayInput.value = localStorage.getItem(SRC_BETWEEN_STARTS_DELAY_KEY) || '1500';
  srcBetweenStartsDelayInput.addEventListener('change', () => {
    localStorage.setItem(SRC_BETWEEN_STARTS_DELAY_KEY, srcBetweenStartsDelayInput.value);
  });

  const SRC_AUTO_UPX_FULLSCREEN_KEY = 'ffstream_srcAutoUpxFullscreenCb';
  const srcAutoUpxFullscreenCb = document.getElementById('srcAutoUpxFullscreenCb');
  srcAutoUpxFullscreenCb.checked = localStorage.getItem(SRC_AUTO_UPX_FULLSCREEN_KEY) === '1';
  srcAutoUpxFullscreenCb.addEventListener('change', () => {
    localStorage.setItem(SRC_AUTO_UPX_FULLSCREEN_KEY, srcAutoUpxFullscreenCb.checked ? '1' : '0');
  });

  function srcApiBase() {
    return srcApiUrlInput.value.trim().replace(/\/$/, '');
  }

  function setSrcMsg(text) {
    srcCtrlMsg.textContent = text;
    addLog('[source] ' + text);
    setTimeout(() => { if (srcCtrlMsg.textContent === text) srcCtrlMsg.textContent = ''; }, 4000);
  }

  // Looks up the process by command each time via /proc/list, same as
  // procmgr.html does -- no cached id in localStorage, so it always
  // reflects whatever the server actually has right now.
  async function srcFindProc() {
    const base = srcApiBase();
    const r = await fetch(base + '/proc/list', { headers: SRC_API_HEADERS });
    if (!r.ok) throw new Error('list failed: ' + r.status);
    const list = await r.json();
    return list.find((p) => p.command === srcCmd()) || null;
  }

  // Re-polls /proc/list after an action and reports what the server
  // actually says -- status/pid, not just "the POST returned 200". This
  // is the confirmation step: a 200 from /start only means the request was
  // accepted, not that the process is actually up.
  async function srcConfirmStatus(actionLabel) {
    try {
      const proc = await srcFindProc();
      if (!proc) {
        summarySourceStatus = 'source: not found on server';
        setSrcMsg(actionLabel + ' -- confirmed: not found on server');
        return null;
      }
      if (proc.status === 'running') {
        summarySourceStatus = 'source: running (pid ' + proc.pid + ')';
        setSrcMsg(actionLabel + ' -- confirmed: running, pid ' + proc.pid);
      } else if (proc.status === 'crashed') {
        let detail = 'crashed';
        if (proc.lastExitCode !== null && proc.lastExitCode !== undefined) detail += ' (exit code ' + proc.lastExitCode + ')';
        if (proc.spawnError) detail += ' — ' + proc.spawnError;
        summarySourceStatus = 'source: ' + detail;
        setSrcMsg(actionLabel + ' -- confirmed: ' + detail);
      } else {
        summarySourceStatus = 'source: stopped';
        setSrcMsg(actionLabel + ' -- confirmed: stopped');
      }
      renderSummary();
      return proc;
    } catch (e) {
      summarySourceStatus = 'source: could not confirm (' + e.message + ')';
      renderSummary();
      setSrcMsg(actionLabel + ' -- could not confirm status: ' + e.message);
      return null;
    }
  }

  async function srcStart() {
    const base = srcApiBase();
    if (!base) { setSrcMsg('set a server URL first'); return; }
    setSrcMsg('starting...');
    try {
      const existing = await srcFindProc();
      if (existing) {
        const r = await fetch(base + '/proc/' + existing.id + '/start', { method: 'POST', headers: SRC_API_HEADERS });
        const data = await r.json();
        if (data.startError) { setSrcMsg('failed to start: ' + data.startError); return; }
      } else {
        const r = await fetch(base + '/proc/new', {
          method: 'POST',
          headers: { ...SRC_API_HEADERS, 'Content-Type': 'application/json' },
          body: JSON.stringify({ name: 'source', command: srcCmd() })
        });
        const data = await r.json();
        if (data.startError) { setSrcMsg('failed to start: ' + data.startError); return; }
      }
      // give the process a moment to actually come up before checking
      await new Promise((resolve) => setTimeout(resolve, 400));
      await srcConfirmStatus('start');
    } catch (e) {
      setSrcMsg('request failed: ' + e.message);
    }
  }

  async function srcStop() {
    const base = srcApiBase();
    if (!base) { setSrcMsg('set a server URL first'); return; }
    setSrcMsg('stopping...');
    try {
      const existing = await srcFindProc();
      if (!existing) { setSrcMsg('nothing to stop (source not found)'); return; }
      await fetch(base + '/proc/' + existing.id + '/stop', { method: 'POST', headers: SRC_API_HEADERS });
      // stop() returns immediately after SIGTERM; give the exit event a
      // moment to land before confirming, same as procmgr.html does
      await new Promise((resolve) => setTimeout(resolve, 400));
      await srcConfirmStatus('stop');
    } catch (e) {
      setSrcMsg('request failed: ' + e.message);
    }
  }

  async function srcRestart() {
    const delayMs = Math.max(0, parseInt(srcRestartDelayInput.value, 10) || 0);
    setSrcMsg('restarting (stop, wait ' + delayMs + 'ms, start)...');
    await srcStop();
    await new Promise((resolve) => setTimeout(resolve, delayMs));
    await srcStart();
  }

  // Same stop-then-start sequence as srcRestart, but calls start() up to
  // srcStartRepeatCount times (with srcRestartStartDelayMs between each),
  // for cases where a single /start doesn't seem to take. Stops early once
  // srcConfirmStatus reports the process actually running.
  async function srcRestartThenStart() {
    const delayMs = Math.max(0, parseInt(srcRestartStartDelayInput.value, 10) || 0);
    const repeatCount = Math.max(1, parseInt(srcStartRepeatInput.value, 10) || 1);
    const betweenStartsMs = Math.max(0, parseInt(srcBetweenStartsDelayInput.value, 10) || 0);
    setSrcMsg('restarting (stop, wait ' + delayMs + 'ms, start x' + repeatCount + ')...');
    await srcStop();
    await new Promise((resolve) => setTimeout(resolve, delayMs));
    for (let i = 1; i <= repeatCount; i++) {
      setSrcMsg('start attempt ' + i + ' of ' + repeatCount + '...');
      await srcStart();
      if (i < repeatCount) await new Promise((resolve) => setTimeout(resolve, betweenStartsMs));
    }
    const autoFsCb = document.getElementById('srcAutoUpxFullscreenCb');
    if (autoFsCb && autoFsCb.checked) {
      const baselineFrameTime = firstFrameArrivalTime; // may already be non-null from a prior stream
      setSrcMsg('waiting for playback to start...');
      const deadline = performance.now() + 30000; // give up after 30s
      while (
        (firstFrameArrivalTime === null || firstFrameArrivalTime === baselineFrameTime) &&
        performance.now() < deadline
      ) {
        await new Promise((resolve) => setTimeout(resolve, 200));
      }
      const gotFreshFrame = firstFrameArrivalTime !== null && firstFrameArrivalTime !== baselineFrameTime;
      if (gotFreshFrame && typeof upxToggleFullscreen === 'function') {
        setSrcMsg('playback started -- entering upscale fullscreen');
        upxToggleFullscreen();
      } else if (!gotFreshFrame) {
        setSrcMsg('gave up waiting for playback to start (30s)');
      }
    }
  }

  document.getElementById('btnSrcStart').addEventListener('click', srcStart);
  document.getElementById('btnSrcStop').addEventListener('click', srcStop);
  document.getElementById('btnSrcRestart').addEventListener('click', srcRestart);
  document.getElementById('btnPageReload').addEventListener('click', () => location.reload());
  document.getElementById('btnSrcRestartThenStart').addEventListener('click', srcRestartThenStart);

  // ---- fullscreen button ----
  // Targets #vWrap (a div wrapping the canvas), not the canvas element
  // directly -- canvases can't render DOM children, so anything we want
  // floating over the video in fullscreen (the draggable clock) has to
  // live in an element that can actually host children. CSS below makes
  // the canvas fill the wrapper the same way it filled the viewport
  // before, so this is visually identical to fullscreening the canvas.
  function wireFullscreenBtn(btnId, wrapEl){
    document.getElementById(btnId).addEventListener('click', () => {
      if (wrapEl.requestFullscreen) {
        wrapEl.requestFullscreen().catch((e) => addLog('fullscreen request failed: ' + e.message, 'warn'));
      } else if (wrapEl.webkitRequestFullscreen) {
        wrapEl.webkitRequestFullscreen();
      } else {
        addLog('fullscreen not supported in this browser', 'warn');
      }
    });
  }
  const vWrap = document.getElementById('vWrap');
  wireFullscreenBtn('fullscreenBtn', vWrap);
  // #aupsWrap also contains #keysLayer (the key overlay buttons), so
  // fullscreening it brings the keys along automatically -- no separate
  // wiring needed for that.
  const aupsWrapForFs = document.getElementById('aupsWrap');
  wireFullscreenBtn('aupsFullscreenBtn', aupsWrapForFs);

  // ---- saved profiles (start delay + ffmpeg command) ----
  // Stored as a JSON array under its own localStorage key, separate from
  // the existing ffstream_wsHost/ffstream_cmd "last used" keys above --
  // those two continue to work exactly as before (whatever was last typed/
  // started persists on reload regardless of profiles). Profiles are a
  // strictly additive layer: selecting one just fills in the existing
  // #ffCmd textarea and #startDelayMs field, same as if you'd typed them
  // yourself -- it does not auto-start ffmpeg or touch the WS/host fields.
  const PROFILES_KEY = 'ffstream_profiles';
  const profileSelect = document.getElementById('profileSelect');
  const profileNameInput = document.getElementById('profileNameInput');
  const startDelayInput = document.getElementById('startDelayMs');

  function loadProfiles() {
    try {
      const raw = localStorage.getItem(PROFILES_KEY);
      const parsed = raw ? JSON.parse(raw) : [];
      return Array.isArray(parsed) ? parsed : [];
    } catch (e) {
      addLog('profiles: failed to parse stored profiles, resetting: ' + e.message, 'warn');
      return [];
    }
  }

  function saveProfiles(profiles) {
    localStorage.setItem(PROFILES_KEY, JSON.stringify(profiles));
  }

  function renderProfileOptions() {
    const profiles = loadProfiles();
    const prevSelected = profileSelect.value;
    profileSelect.innerHTML = '<option value="">-- select --</option>';
    for (const p of profiles) {
      const opt = document.createElement('option');
      opt.value = p.name;
      opt.textContent = p.name;
      profileSelect.appendChild(opt);
    }
    // Keep the previous selection if it still exists (e.g. after a delete
    // of a *different* profile), otherwise fall back to the placeholder.
    if (profiles.some(p => p.name === prevSelected)) {
      profileSelect.value = prevSelected;
    }
  }
  renderProfileOptions();

  profileSelect.addEventListener('change', () => {
    const name = profileSelect.value;
    if (!name) return;
    const profiles = loadProfiles();
    const match = profiles.find(p => p.name === name);
    if (!match) return;
    ffCmdInput.value = match.cmd;
    startDelayInput.value = match.startDelayMs;
    profileNameInput.value = match.name;
    localStorage.setItem(FF_CMD_KEY, match.cmd); // keep "last used" in sync too
    addLog('profile "' + name + '" loaded', 'ok');
  });

  document.getElementById('btnProfileSave').addEventListener('click', () => {
    const name = profileNameInput.value.trim();
    if (!name) { addLog('profile save: enter a name first', 'warn'); return; }
    const profiles = loadProfiles();
    const entry = {
      name,
      cmd: ffCmdInput.value,
      startDelayMs: Math.max(0, parseInt(startDelayInput.value, 10) || 0)
    };
    const idx = profiles.findIndex(p => p.name === name);
    if (idx >= 0) profiles[idx] = entry; else profiles.push(entry);
    saveProfiles(profiles);
    renderProfileOptions();
    profileSelect.value = name;
    addLog('profile "' + name + '" saved', 'ok');
  });

  document.getElementById('btnProfileDelete').addEventListener('click', () => {
    const name = profileSelect.value || profileNameInput.value.trim();
    if (!name) { addLog('profile delete: no profile selected', 'warn'); return; }
    let profiles = loadProfiles();
    const existed = profiles.some(p => p.name === name);
    profiles = profiles.filter(p => p.name !== name);
    saveProfiles(profiles);
    renderProfileOptions();
    if (existed) addLog('profile "' + name + '" deleted', 'ok');
    else addLog('profile "' + name + '" not found', 'warn');
  });

  // ---- expose for eval scratchpad (see bottom of file) ----
  window.__AUPS_CTX = window.__AUPS_CTX || {};
  window.__AUPS_CTX.core = {
    v, canvas, ctx, statusEl, qlenEl, playedEl, bytesRecvEl,
    logLines, addLog, setStatus, renderSummary,
    get decoder(){ return decoder; }, get decoderConfigured(){ return decoderConfigured; },
    frameQueue, get started(){ return started; },
    get firstFrameArrivalTime(){ return firstFrameArrivalTime; },
    get playedCount(){ return playedCount; }, get bytesRecvTotal(){ return bytesRecvTotal; },
    get activeWs(){ return activeWs; }, wsByteBuffer
  };
})();
</script>

<script>
// --- WebGL edge-aware upsampler ---
// Two-pass: (1) bicubic-ish upscale via bilinear + sharpen kernel using local
// gradient magnitude to modulate sharpening strength (stronger near edges,
// weaker in flat regions) — this is the general FSRCNN/RAVU idea (don't
// sharpen noise/flat areas, do sharpen structure) implemented as a hand
// written shader rather than a trained net.
const VERT = `
attribute vec2 aPos;
varying vec2 vUv;
uniform float uFlipY;
void main(){
  float v = mix((aPos.y+1.0)*0.5, (1.0-aPos.y)*0.5, uFlipY);
  vUv = vec2((aPos.x+1.0)*0.5, v);
  gl_Position = vec4(aPos,0.0,1.0);
}`;

// FRAG_SRC is a template with a __SELFSIM__ define toggle so we compile two
// program variants (cheap noise-only detail synth vs. the heavier
// self-similarity search) instead of branching at runtime inside a hot loop.
function buildFrag(selfSim, rcas){
return `
precision highp float;
#define SELFSIM_ENABLED ${selfSim ? '1' : '0'}
#define RCAS_ENABLED ${rcas ? '1' : '0'}
varying vec2 vUv;
uniform sampler2D uTex;
uniform vec2 uSrcSize;
uniform vec2 uDstSize;
uniform float uPassIdx;
uniform float uPassCount;
uniform float uEdgeSens;
uniform float uSharp0;
uniform float uSharp1;
uniform float uRingClamp;
uniform float uBlendCurve;
uniform float uGradRadius;
uniform float uBicubicMix;
uniform float uDenoise;
uniform float uDenoiseRadius;
uniform float uChromaDenoise;
uniform float uChromaSharpenMix;
uniform float uSheenAlpha;
uniform float uSheenSmooth;
uniform float uSheenThresh;
uniform float uDetailAmt;
uniform float uDetailScale;

float luma(vec3 c){ return dot(c, vec3(0.299,0.587,0.114)); }

// crude RGB<->YCbCr so chroma can be smoothed independently of luma —
// color blotching/banding often survives a luma-only denoise because it
// lives in Cb/Cr, not in the brightness channel
vec2 toCbCr(vec3 c, float y){
  float cb = (c.b - y) * 0.565;
  float cr = (c.r - y) * 0.713;
  return vec2(cb, cr);
}
vec3 fromYCbCr(float y, vec2 cbcr){
  float cb = cbcr.x, cr = cbcr.y;
  float r = y + cr/0.713;
  float b = y + cb/0.565;
  // reconstruct green from the luma equation rather than inverting a
  // 3x3 matrix, then clamp so rounding in cb/cr can't send g out of range
  float g = (y - 0.299*r - 0.114*b) / 0.587;
  return clamp(vec3(r, g, b), 0.0, 1.0);
}

// Cubic B-spline weights for a 1D offset t in [0,1]. Unlike Catmull-Rom
// (which interpolates exactly through sample points and can overshoot,
// producing ringing/halos), the uniform B-spline is an *approximating*
// spline -- always smooth, never overshoots, no negative lobes. Trades a
// little sharpness for a more natural, photographic look with no ringing.
vec4 cubicWeights(float t){
  float t2 = t*t;
  float t3 = t2*t;
  vec4 w;
  w.x = (1.0 - 3.0*t + 3.0*t2 -       t3) / 6.0;
  w.y = (4.0        - 6.0*t2 + 3.0*t3) / 6.0;
  w.z = (1.0 + 3.0*t + 3.0*t2 - 3.0*t3) / 6.0;
  w.w = t3 / 6.0;
  return w;
}

// 16-tap bicubic (B-spline) sample, separated into row passes.
vec3 sampleBicubic(sampler2D tex, vec2 uv, vec2 texel){
  vec2 p = uv/texel - 0.5;
  vec2 f = fract(p);
  vec2 base = (floor(p) + 0.5) * texel;

  vec4 wx = cubicWeights(f.x);
  vec4 wy = cubicWeights(f.y);

  vec3 result = vec3(0.0);
  for(int j=-1;j<=2;j++){
    vec3 rowSum = vec3(0.0);
    float wyv = (j==-1)?wy.x:(j==0)?wy.y:(j==1)?wy.z:wy.w;
    for(int i=-1;i<=2;i++){
      float wxv = (i==-1)?wx.x:(i==0)?wx.y:(i==1)?wx.z:wx.w;
      vec2 off = vec2(float(i), float(j)) * texel;
      rowSum += texture2D(tex, base + off).rgb * wxv;
    }
    result += rowSum * wyv;
  }
  return result;
}

// edge-preserving (bilateral-ish) degrain: averages a small neighborhood
// weighted by both spatial distance and how close each sample's luma is
// to the center (range weight), so grain/noise gets smoothed in flat
// areas without dragging real edges along with it. Fixed 5x5 taps with
// the radius/strength driven by uniforms so cost stays bounded.
vec3 denoise(sampler2D tex, vec2 uv, vec2 texel, vec3 center, float radiusPx, float strength){
  if(strength <= 0.0001) return center;
  float lc = luma(center);
  vec3 sum = vec3(0.0);
  float wsum = 0.0;
  // range sigma shrinks as strength increases -> more aggressive at high strength.
  // clamp internally past 1 -- mix() would drive sigma to zero/negative there,
  // which blows up the exp() below (strength range past 1 is unclamped at the
  // UI level on purpose, see the slider label).
  float rangeSigma = mix(0.35, 0.06, clamp(strength, 0.0, 1.0));
  for(int j=-2;j<=2;j++){
    for(int i=-2;i<=2;i++){
      vec2 off = vec2(float(i), float(j)) * (radiusPx * 0.5) * texel;
      vec3 samp = texture2D(tex, uv + off).rgb;
      float spatialD = length(vec2(float(i),float(j)));
      float spatialW = exp(-(spatialD*spatialD) / (2.0*2.0*2.0));
      float rangeD = luma(samp) - lc;
      float rangeW = exp(-(rangeD*rangeD) / (2.0*rangeSigma*rangeSigma));
      float w = spatialW * rangeW;
      sum += samp * w;
      wsum += w;
    }
  }
  vec3 avg = wsum > 0.0001 ? sum/wsum : center;
  return mix(center, avg, strength);
}

// chroma-only denoise: same bilateral-ish weighting, but the range term
// keys off luma similarity (so we don't blur across real edges) while the
// thing being averaged is Cb/Cr, not RGB — smooths color blotching without
// softening luminance detail
vec2 denoiseChroma(sampler2D tex, vec2 uv, vec2 texel, vec3 center, float radiusPx, float strength){
  float lc = luma(center);
  vec2 ccenter = toCbCr(center, lc);
  if(strength <= 0.0001) return ccenter;
  vec2 sum = vec2(0.0);
  float wsum = 0.0;
  // same clamp rationale as denoise() above -- keeps sigma positive past 1
  float rangeSigma = mix(0.35, 0.06, clamp(strength, 0.0, 1.0));
  for(int j=-2;j<=2;j++){
    for(int i=-2;i<=2;i++){
      vec2 off = vec2(float(i), float(j)) * (radiusPx * 0.5) * texel;
      vec3 samp = texture2D(tex, uv + off).rgb;
      float ly = luma(samp);
      vec2 cc = toCbCr(samp, ly);
      float spatialD = length(vec2(float(i),float(j)));
      float spatialW = exp(-(spatialD*spatialD) / (2.0*2.0*2.0));
      float rangeD = ly - lc;
      float rangeW = exp(-(rangeD*rangeD) / (2.0*rangeSigma*rangeSigma));
      float w = spatialW * rangeW;
      sum += cc * w;
      wsum += w;
    }
  }
  vec2 cavg = wsum > 0.0001 ? sum/wsum : ccenter;
  return mix(ccenter, cavg, strength);
}

// sheen/reflection pass: a soft directional highlight keyed off bright,
// locally-smooth regions, rather than a generic glow-from-bright-pixels
// bloom. "Smoothness" controls how tight the falloff is: low = soft,
// spread-out glow; high = a narrow, mirror-like streak. Operates on luma
// only — this is meant to look like light sheen across a surface, not a
// color effect, so it's applied as a white-ish additive highlight.
vec3 sheen(sampler2D tex, vec2 uv, vec2 texel, vec3 base, float alpha, float smoothness, float thresh){
  if(alpha <= 0.0001) return base;
  // clamp smoothness internally past 1 -- mix() would drive radiusPx negative
  // there, flipping the sample offsets (smoothness is left unclamped at the
  // UI level on purpose, see the slider label)
  float radiusPx = mix(6.0, 1.5, clamp(smoothness, 0.0, 1.0)); // smoother = tighter sample spread
  float sum = 0.0;
  float wsum = 0.0;
  // local variance (of luma) estimated from the same tap ring tells us how
  // "flat" a region is -- a mirror-like sheen should favor smooth surfaces,
  // not grainy/noisy ones
  float lsum = 0.0, lsqsum = 0.0;
  const int TAPS = 3;
  for(int j=-TAPS;j<=TAPS;j++){
    for(int i=-TAPS;i<=TAPS;i++){
      vec2 off = vec2(float(i), float(j)) * radiusPx * texel;
      float ly = luma(texture2D(tex, uv + off).rgb);
      float d = length(vec2(float(i),float(j))) / float(TAPS);
      float w = exp(-(d*d) * 2.0);
      // clamp the denominator floor higher than before -- thresh past 1 would
      // otherwise divide by a near-zero denominator and blow the result out
      float over = max(ly - thresh, 0.0) / max(1.0 - thresh, 0.02);
      sum += over * w;
      wsum += w;
      lsum += ly * w;
      lsqsum += ly*ly*w;
    }
  }
  float meanL = wsum > 0.0001 ? lsum/wsum : 0.0;
  float varL = max(wsum > 0.0001 ? lsqsum/wsum - meanL*meanL : 0.0, 0.0);
  float flatness = exp(-varL * 40.0); // ~1 on smooth surfaces, ->0 on noisy/detailed ones
  float sheenAmt = (wsum > 0.0001 ? sum/wsum : 0.0) * flatness;
  // mirror-like at high smoothness: push the response curve so only the
  // brightest/flattest spots pop, instead of a broad diffuse wash
  float curve = mix(1.0, 3.0, smoothness);
  sheenAmt = pow(clamp(sheenAmt, 0.0, 1.0), curve);
  return base + vec3(sheenAmt * alpha);
}

// cheap hash-based value noise, a couple octaves, used as the "invented"
// high-frequency signal for detail hallucination
float hash(vec2 p){
  return fract(sin(dot(p, vec2(127.1,311.7))) * 43758.5453123);
}
float valueNoise(vec2 p){
  vec2 i = floor(p), f = fract(p);
  float a = hash(i), b = hash(i+vec2(1.0,0.0));
  float c = hash(i+vec2(0.0,1.0)), d = hash(i+vec2(1.0,1.0));
  vec2 u = f*f*(3.0-2.0*f);
  return mix(mix(a,b,u.x), mix(c,d,u.x), u.y) * 2.0 - 1.0; // [-1,1]
}
float fbm2(vec2 p){
  return valueNoise(p)*0.6 + valueNoise(p*2.07)*0.3 + valueNoise(p*4.13)*0.1;
}

// procedural detail hallucination: synthesize plausible micro-texture in
// regions that have SOME structure (faint gradient) but aren't flat or a
// hard edge -- exactly the band bicubic smears into mush. Amplitude is
// modulated by local gradient magnitude and by inverse-flatness so pure
// flat fields and already-sharp edges are left alone.
vec3 detailSynthNoise(vec2 uv, vec2 texel, vec3 base, float gradMag, float amount, float scale){
  if(amount <= 0.0001) return base;
  // only trigger in the mid-band: some gradient present, but not already
  // a strong edge (which the real sharpen pass already handles)
  float lowBand = smoothstep(0.02, 0.12, gradMag);
  float highBand = 1.0 - smoothstep(0.35, 0.7, gradMag);
  float trigger = lowBand * highBand;
  float n = fbm2(uv / texel * 0.5 * scale);
  float amt = n * trigger * amount * 0.12; // keep subtle -- texture, not grain
  return base + vec3(amt);
}

#if SELFSIM_ENABLED
// self-similarity detail: for the current patch, search a small ring of
// candidate offset patches, score by luma-pattern similarity, and pull in
// a bit of the best match's high-frequency residual (sample minus a
// blurred version of itself). This invents texture that matches what's
// actually in the image locally, rather than generic noise -- heavier
// (9 candidate patches x a few taps each) so it's checkbox-gated.
vec3 detailSynthSelfSim(sampler2D tex, vec2 uv, vec2 texel, vec3 base, float gradMag, float amount, float scale){
  if(amount <= 0.0001) return base;
  float lowBand = smoothstep(0.02, 0.12, gradMag);
  float highBand = 1.0 - smoothstep(0.35, 0.7, gradMag);
  float trigger = lowBand * highBand;
  if(trigger <= 0.001) return base;

  float cLuma = luma(base);
  vec2 searchR = 6.0 * scale * texel;

  vec3 bestResidual = vec3(0.0);
  float bestScore = -1.0;

  const int CANDS = 8;
  for(int k=0;k<CANDS;k++){
    float ang = (float(k)/float(CANDS)) * 6.28318;
    vec2 off = vec2(cos(ang), sin(ang)) * searchR;
    vec3 cand = texture2D(tex, uv + off).rgb;
    vec3 candBlur = (
      texture2D(tex, uv + off + vec2( texel.x,0.0)).rgb +
      texture2D(tex, uv + off + vec2(-texel.x,0.0)).rgb +
      texture2D(tex, uv + off + vec2(0.0, texel.y)).rgb +
      texture2D(tex, uv + off + vec2(0.0,-texel.y)).rgb
    ) * 0.25;
    float candLuma = luma(cand);
    float score = -abs(candLuma - cLuma); // higher (closer to 0) = more similar
    if(score > bestScore){
      bestScore = score;
      bestResidual = cand - candBlur; // the candidate's own high-freq content
    }
  }
  float amt = trigger * amount * 0.5;
  return base + bestResidual * amt;
}
#endif

void main(){
  vec2 texel = 1.0/uSrcSize;
  vec2 uv = vUv;

  // bicubic base sample instead of plain bilinear — sharper starting point
  vec3 base = sampleBicubic(uTex, uv, texel);

#if RCAS_ENABLED
  // RCAS-style pre-pass: estimate edge strength up front (cheap Sobel on
  // the raw source) so denoise/chroma-denoise can hold back on edges
  // instead of blurring real detail -- same spirit as AMD FSR's RCAS,
  // just applied to our own denoise/sheen stages rather than a single
  // contrast-adaptive sharpen.
  vec3 pN = texture2D(uTex, uv + vec2(0.0,-texel.y)).rgb;
  vec3 pS = texture2D(uTex, uv + vec2(0.0, texel.y)).rgb;
  vec3 pE = texture2D(uTex, uv + vec2( texel.x,0.0)).rgb;
  vec3 pW = texture2D(uTex, uv + vec2(-texel.x,0.0)).rgb;
  float preGmag = length(vec2(luma(pE)-luma(pW), luma(pS)-luma(pN)));
  float preEdge = clamp(preGmag * uEdgeSens, 0.0, 1.0);

  // cheap "sky/cloud tile" identity check, reusing the 4 taps above: not a
  // per-pixel richness blend, just a coarse yes/no on whether this whole
  // little neighborhood LOOKS like sky -- bright AND flat, together. Either
  // one alone misfires (a bright wall, a dark smooth shadow); the combo is a
  // solid identity test. If it's a sky tile, we don't try to be clever about
  // partial correction -- just back off hard across denoise/detail/sharpen.
  float preCLuma = luma(base);
  float preMean = (preCLuma + luma(pN) + luma(pS) + luma(pE) + luma(pW)) * 0.2;
  float preVar = (pow(preCLuma-preMean,2.0) + pow(luma(pN)-preMean,2.0) +
                  pow(luma(pS)-preMean,2.0) + pow(luma(pE)-preMean,2.0) +
                  pow(luma(pW)-preMean,2.0)) * 0.2;
  float preBright = smoothstep(0.35, 0.55, preMean);      // bright-ish or brighter
  float preFlat = 1.0 - smoothstep(0.0008, 0.004, preVar); // flat neighborhood
  float preSkyTile = preBright * preFlat;                  // both -> "this is sky"

  // denoise/chroma strength tapers toward 0 as preEdge -> 1, so edges keep
  // their noise (left for sharpen to handle) and flat areas get full denoise.
  // on a sky tile, skip that taper almost entirely -- a cloud boundary is
  // registering as a weak "edge" here, but it's sky, so just denoise it like
  // the rest of the sky instead of leaving noise sitting on the boundary.
  float preEdgeEff = preEdge * (1.0 - 0.85 * preSkyTile);
  float denoiseGate = 1.0 - preEdgeEff;
#else
  float denoiseGate = 1.0;
#endif

  // degrain/denoise the base sample before any edge/sharpen logic runs,
  // so sharpening doesn't amplify sensor/compression noise
  base = denoise(uTex, uv, texel, base, uDenoiseRadius, uDenoise * denoiseGate);

  // chroma-only pass runs after the luma/RGB denoise above, keyed off the
  // (already-denoised) base so the two don't fight over the same samples
  if(uChromaDenoise * denoiseGate > 0.0001){
    float baseLuma = luma(base);
    vec2 cc = denoiseChroma(uTex, uv, texel, base, uDenoiseRadius, uChromaDenoise * denoiseGate);
    base = fromYCbCr(baseLuma, cc);
  }

  // neighborhood for gradient estimate, radius configurable (1 = crisper/
  // noisier 3x3, 2 = smoother 5x5, current default) for different scale
  // factors / source noise levels
  float gr = uGradRadius;
  vec3 n  = texture2D(uTex, uv + vec2(0.0,-gr*texel.y)).rgb;
  vec3 s  = texture2D(uTex, uv + vec2(0.0, gr*texel.y)).rgb;
  vec3 e  = texture2D(uTex, uv + vec2( gr*texel.x,0.0)).rgb;
  vec3 w  = texture2D(uTex, uv + vec2(-gr*texel.x,0.0)).rgb;
  vec3 ne = texture2D(uTex, uv + vec2( gr*texel.x,-gr*texel.y)).rgb;
  vec3 nw = texture2D(uTex, uv + vec2(-gr*texel.x,-gr*texel.y)).rgb;
  vec3 se = texture2D(uTex, uv + vec2( gr*texel.x, gr*texel.y)).rgb;
  vec3 sw = texture2D(uTex, uv + vec2(-gr*texel.x, gr*texel.y)).rgb;

  float ln=luma(n), ls=luma(s), le=luma(e), lw=luma(w);
  float lne=luma(ne), lnw=luma(nw), lse=luma(se), lsw=luma(sw);

  // Sobel gradient -> direction + magnitude
  float gx = (lnw + 2.0*lw + lsw) - (lne + 2.0*le + lse);
  float gy = (lnw + 2.0*ln + lne) - (lsw + 2.0*ls + lse);
  float gmag = length(vec2(gx,gy));
  float edge = clamp(gmag * uEdgeSens, 0.0, 1.0);

  // full 9-tap "is this a sky/cloud tile" identity check -- same bright+flat
  // combo as the pre-pass above, just over the wider neighborhood we
  // already sample for the gradient. coarse tile-level yes/no, not a
  // per-pixel blend: a cloud boundary and a forest canopy edge can have
  // near-identical gmag, but the forest tile is dark+noisy (leaves
  // everywhere) while the cloud tile is bright+uniform except right at the
  // one gmag-detected boundary pixel.
  float cLuma = luma(base);
  float mean9 = (cLuma+ln+ls+le+lw+lne+lnw+lse+lsw) * (1.0/9.0);
  float var9 = (pow(cLuma-mean9,2.0)+pow(ln-mean9,2.0)+pow(ls-mean9,2.0)+
                pow(le-mean9,2.0)+pow(lw-mean9,2.0)+pow(lne-mean9,2.0)+
                pow(lnw-mean9,2.0)+pow(lse-mean9,2.0)+pow(lsw-mean9,2.0)) * (1.0/9.0);
  float bright9 = smoothstep(0.35, 0.55, mean9);
  float flat9 = 1.0 - smoothstep(0.0008, 0.004, var9);
  float skyTile = bright9 * flat9;

  // detail hallucination runs on the bicubic base, before the directional
  // sharpen, so the sharpen pass can still act on the synthesized texture.
  // on a sky tile just kill it near-outright: lowBand/highBand alone fire on
  // any gradient in the "plausible micro-detail" range, which is exactly a
  // soft cloud edge's gradient too, and there's no real texture there to
  // extend -- it's sky.
  float detailGate = 1.0 - 0.95 * skyTile;
  base = detailSynthNoise(uv, texel, base, gmag, uDetailAmt * detailGate, uDetailScale);
#if SELFSIM_ENABLED
  base = detailSynthSelfSim(uTex, uv, texel, base, gmag, uDetailAmt * detailGate, uDetailScale);
#endif

  // edge direction (tangent, i.e. perpendicular to gradient) so we can
  // sharpen ACROSS the edge and blur ALONG it (anisotropic) instead of
  // sharpening isotropically, which softens jaggies on diagonals
  vec2 gdir = vec2(gx, gy);
  float glen = max(length(gdir), 1e-5);
  vec2 edgeDir = vec2(-gdir.y, gdir.x) / glen;   // tangent (along edge)
  vec2 normDir = gdir / glen;                     // normal (across edge)

  // sample along the edge tangent (smooths jaggies without softening the
  // edge itself) and across the normal (drives the unsharp mask)
  vec3 along1 = texture2D(uTex, uv + edgeDir*texel).rgb;
  vec3 along2 = texture2D(uTex, uv - edgeDir*texel).rgb;
  vec3 across1 = texture2D(uTex, uv + normDir*texel).rgb;
  vec3 across2 = texture2D(uTex, uv - normDir*texel).rgb;

  vec3 tangentAvg = (along1+along2)*0.5;
  vec3 normalAvg = (across1+across2)*0.5;
  vec3 isoAvg = (n+s+e+w)*0.25;

  // blend curve reshapes edge->blend-weight: >1 makes it commit to the
  // directional sample only near strong edges (more conservative),
  // <1 makes it switch to directional mode more aggressively on weak edges
  float blendW = pow(edge, uBlendCurve);

  // blend: near strong edges use directional (tangent-blurred / normal-
  // sharpened) sample; in flat regions fall back to isotropic average
  vec3 avg = mix(isoAvg, tangentAvg, blendW);
  vec3 sharpEstimate = base - mix(isoAvg, normalAvg, blendW);

  // later passes operate on already-upscaled (softer, less reliable)
  // data, so taper sharpening strength across the pass chain to avoid
  // compounding ringing
  float passFrac = uPassCount > 1.0 ? uPassIdx/(uPassCount-1.0) : 0.0;
  float strength = mix(uSharp0, uSharp1, passFrac);

  // luma/chroma-split sharpening: the eye resolves luminance detail far
  // better than color detail (the same premise subpixel font AA exploits
  // by driving R/G/B strokes independently) -- here we get the practical
  // equivalent by applying full sharpen strength to luma and a reduced
  // (or zero) strength to Cb/Cr, instead of sharpening R/G/B uniformly.
  // uChromaSharpenMix: 0 = chroma sharpened same as luma (old behavior),
  // 1 = chroma gets no sharpen push at all (luma-only, cleanest colors).
  // on a sky tile, back the sharpen push off hard too -- but only where edge
  // is weak-ish: a real hard silhouette (cloud against dark sky) should
  // still get its push, (1-edge) protects that regardless of skyTile, since
  // a saturated edge collapses the (1-edge) factor to ~0 either way.
  float skyGate = 1.0 - 0.9 * skyTile * (1.0 - edge);
  vec3 pushRGB = sharpEstimate * (strength * edge * skyGate);
  float pushY = luma(pushRGB);
  vec2 pushCbCr = toCbCr(pushRGB, pushY);
  // clamped -- past 1 this would flip sign and invert the chroma sharpen
  // push rather than just reducing it further, which isn't useful
  vec3 pushSplit = fromYCbCr(pushY, pushCbCr * (1.0 - clamp(uChromaSharpenMix, 0.0, 1.0)));

  vec3 sharpened = base + pushSplit;

  // ringing clamp: limits how far the sharpen push can move a pixel away
  // from its bicubic base value, to avoid halo blowup near hard edges
  sharpened = clamp(sharpened, base - uRingClamp, base + uRingClamp);
  sharpened = clamp(sharpened, 0.0, 1.0);

  // escape hatch: blend the whole effect back toward the plain bicubic
  // base sample, in case the effect is still too strong overall. clamped
  // here -- past 1 this would overshoot past the base sample in the
  // opposite direction from the sharpen push, which isn't a "stronger"
  // version of this control, just a different (confusing) one.
  vec3 outColor = mix(sharpened, base, clamp(uBicubicMix, 0.0, 1.0));

  // sheen/reflection goes last, on the final color, so it reads as a
  // surface highlight sitting on top of the upscaled+sharpened result
  // rather than getting partially undone by the ringing clamp
#if RCAS_ENABLED
  // sheen is a surface-gloss effect -- it should sit on flat/smooth
  // material, not wash out over real high-frequency edges, so gate its
  // alpha by inverse-edge the same way denoise was gated above
  float sheenGate = 1.0 - edge;
#else
  float sheenGate = 1.0;
#endif
  outColor = sheen(uTex, uv, texel, outColor, uSheenAlpha * sheenGate, uSheenSmooth, uSheenThresh);

  gl_FragColor = vec4(clamp(outColor,0.0,1.0), 1.0);
}`;
}

</script>
<script>
(function(){
  // ---- settings state (ported from aups24.html, same keys/defaults) ----
  const DEFAULTS = { s0: 0.95, s1: 0.55, es: 2.0, rc: 0.35, dc: 1.0, gr: 2, bm: 0.0, dn: 0.0, dr: 1.5, cdn: 0.0, csm: 0.0, gl: 0.0, gs: 0.5, gt: 0.65, ds: 0.0, dsc: 1.0, selfSim: false, rcas: false };
  const LS_KEY = 'aups.sharpenSettings';
  let settings = {...DEFAULTS};

  function loadSettings(){
    try{
      const raw = localStorage.getItem(LS_KEY);
      if(raw){ settings = {...DEFAULTS, ...JSON.parse(raw)}; }
    }catch(e){}
  }
  function saveSettings(){
    try{ localStorage.setItem(LS_KEY, JSON.stringify(settings)); }catch(e){}
  }

  const sliderIds = ['s0','s1','es','rc','dc','gr','bm','dn','dr','cdn','csm','gl','gs','gt','ds','dsc'];
  const intSliders = new Set(['gr']);
  function formatVal(id, val){ return intSliders.has(id) ? String(val) : val.toFixed(2); }

  function applySettingsToUI(){
    sliderIds.forEach(id=>{
      const el = document.getElementById('aups-'+id);
      const label = document.getElementById('v-'+id);
      if(!el) return;
      el.value = settings[id];
      label.textContent = formatVal(id, settings[id]);
    });
    document.getElementById('aups-selfSim').checked = !!settings.selfSim;
    document.getElementById('aups-rcas').checked = !!settings.rcas;
  }

  loadSettings();
  applySettingsToUI();

  let needsRebuild = true; // set when selfSim/rcas change -> shader program must recompile

  sliderIds.forEach(id=>{
    document.getElementById('aups-'+id).addEventListener('input', e=>{
      const val = parseFloat(e.target.value);
      settings[id] = val;
      document.getElementById('v-'+id).textContent = formatVal(id, val);
      saveSettings();
    });
  });
  document.getElementById('aups-selfSim').addEventListener('change', e=>{
    settings.selfSim = e.target.checked; saveSettings(); needsRebuild = true;
  });
  document.getElementById('aups-rcas').addEventListener('change', e=>{
    settings.rcas = e.target.checked; saveSettings(); needsRebuild = true;
  });
  document.getElementById('aupsReset').addEventListener('click', ()=>{
    settings = {...DEFAULTS}; applySettingsToUI(); saveSettings(); needsRebuild = true;
  });

  document.getElementById('aupsExport').addEventListener('click', ()=>{
    const payload = { _meta: { tool: 'aups-ffclient-settings', version: 1, exportedAt: new Date().toISOString() }, settings };
    const blob = new Blob([JSON.stringify(payload, null, 2)], {type:'application/json'});
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = 'aups-settings.json';
    document.body.appendChild(a); a.click(); a.remove();
    URL.revokeObjectURL(url);
  });
  document.getElementById('aupsImport').addEventListener('click', ()=>{
    document.getElementById('aupsImportFile').click();
  });
  document.getElementById('aupsImportFile').addEventListener('change', e=>{
    const f = e.target.files[0];
    if(!f) return;
    const reader = new FileReader();
    reader.onload = ()=>{
      try{
        const parsed = JSON.parse(reader.result);
        const incoming = parsed && parsed.settings ? parsed.settings : parsed;
        if(typeof incoming !== 'object' || incoming === null) throw new Error('not an object');
        sliderIds.forEach(id=>{
          const v = incoming[id];
          if(typeof v === 'number' && !isNaN(v)) settings[id] = v;
        });
        if(typeof incoming.selfSim === 'boolean') settings.selfSim = incoming.selfSim;
        if(typeof incoming.rcas === 'boolean') settings.rcas = incoming.rcas;
        applySettingsToUI();
        saveSettings();
        needsRebuild = true;
      }catch(err){
        alert('Could not import: '+err.message);
      }
      e.target.value = '';
    };
    reader.readAsText(f);
  });

  // ---- named profiles (full settings snapshot), same pattern as the
  // ffmpeg cmdPanel profiles above but under their own localStorage key ----
  const PROFILES_KEY = 'aups.profiles';
  const profileSelect = document.getElementById('aupsProfileSelect');
  const profileNameInput = document.getElementById('aupsProfileNameInput');

  function loadProfiles(){
    try{
      const raw = localStorage.getItem(PROFILES_KEY);
      const parsed = raw ? JSON.parse(raw) : [];
      return Array.isArray(parsed) ? parsed : [];
    }catch(e){ return []; }
  }
  function saveProfiles(profiles){ localStorage.setItem(PROFILES_KEY, JSON.stringify(profiles)); }
  function renderProfileOptions(){
    const profiles = loadProfiles();
    const prevSelected = profileSelect.value;
    profileSelect.innerHTML = '<option value="">-- select --</option>';
    for(const p of profiles){
      const opt = document.createElement('option');
      opt.value = p.name; opt.textContent = p.name;
      profileSelect.appendChild(opt);
    }
    if(profiles.some(p=>p.name===prevSelected)) profileSelect.value = prevSelected;
  }
  renderProfileOptions();

  profileSelect.addEventListener('change', ()=>{
    const name = profileSelect.value;
    if(!name) return;
    const match = loadProfiles().find(p=>p.name===name);
    if(!match) return;
    settings = {...DEFAULTS, ...match.settings};
    applySettingsToUI();
    saveSettings();
    profileNameInput.value = name;
    needsRebuild = true;
  });
  document.getElementById('aupsProfileSave').addEventListener('click', ()=>{
    const name = profileNameInput.value.trim();
    if(!name) return;
    const profiles = loadProfiles();
    const entry = { name, settings: {...settings} };
    const idx = profiles.findIndex(p=>p.name===name);
    if(idx>=0) profiles[idx]=entry; else profiles.push(entry);
    saveProfiles(profiles);
    renderProfileOptions();
    profileSelect.value = name;
  });
  document.getElementById('aupsProfileDelete').addEventListener('click', ()=>{
    const name = profileSelect.value || profileNameInput.value.trim();
    if(!name) return;
    let profiles = loadProfiles();
    profiles = profiles.filter(p=>p.name!==name);
    saveProfiles(profiles);
    renderProfileOptions();
  });

  // ---- WebGL setup: source texture is the LIVE #v canvas, re-uploaded
  // every frame (texImage2D straight from the canvas element, same as
  // aups24.html did from an <img>) -- this is the only structural change
  // from the POC: single-shot "load image, render once" becomes a rAF
  // loop that keeps re-rendering off whatever #v currently shows. ----
  const srcCanvas = document.getElementById('v');
  const outCanvas = document.getElementById('aupsOut');
  const enabledCb = document.getElementById('aupsEnabledCb');
  const factorSel = document.getElementById('aupsFactor');
  const timeEl = document.getElementById('aupsTime');

  const gl = outCanvas.getContext('webgl', {antialias:false, preserveDrawingBuffer:true});
  if(!gl){ timeEl.textContent = 'no webgl'; return; }

  let prog = null, uLoc = {}, aPos = null, quad = null;

  function compileShader(type, src){
    const sh = gl.createShader(type);
    gl.shaderSource(sh, src);
    gl.compileShader(sh);
    if(!gl.getShaderParameter(sh, gl.COMPILE_STATUS)) throw new Error(gl.getShaderInfoLog(sh));
    return sh;
  }

  function buildProgram(){
    if(prog) gl.deleteProgram(prog);
    prog = gl.createProgram();
    gl.attachShader(prog, compileShader(gl.VERTEX_SHADER, VERT));
    gl.attachShader(prog, compileShader(gl.FRAGMENT_SHADER, buildFrag(!!settings.selfSim, !!settings.rcas)));
    gl.linkProgram(prog);
    if(!gl.getProgramParameter(prog, gl.LINK_STATUS)){
      throw new Error(gl.getProgramInfoLog(prog));
    }
    gl.useProgram(prog);

    if(!quad){
      quad = gl.createBuffer();
      gl.bindBuffer(gl.ARRAY_BUFFER, quad);
      gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([-1,-1, 1,-1, -1,1, 1,1]), gl.STATIC_DRAW);
    }
    aPos = gl.getAttribLocation(prog, 'aPos');
    gl.bindBuffer(gl.ARRAY_BUFFER, quad);
    gl.enableVertexAttribArray(aPos);
    gl.vertexAttribPointer(aPos, 2, gl.FLOAT, false, 0, 0);

    uLoc = {
      uTex: gl.getUniformLocation(prog,'uTex'),
      uSrcSize: gl.getUniformLocation(prog,'uSrcSize'),
      uDstSize: gl.getUniformLocation(prog,'uDstSize'),
      uFlipY: gl.getUniformLocation(prog,'uFlipY'),
      uPassIdx: gl.getUniformLocation(prog,'uPassIdx'),
      uPassCount: gl.getUniformLocation(prog,'uPassCount'),
      uEdgeSens: gl.getUniformLocation(prog,'uEdgeSens'),
      uSharp0: gl.getUniformLocation(prog,'uSharp0'),
      uSharp1: gl.getUniformLocation(prog,'uSharp1'),
      uRingClamp: gl.getUniformLocation(prog,'uRingClamp'),
      uBlendCurve: gl.getUniformLocation(prog,'uBlendCurve'),
      uGradRadius: gl.getUniformLocation(prog,'uGradRadius'),
      uBicubicMix: gl.getUniformLocation(prog,'uBicubicMix'),
      uDenoise: gl.getUniformLocation(prog,'uDenoise'),
      uDenoiseRadius: gl.getUniformLocation(prog,'uDenoiseRadius'),
      uChromaDenoise: gl.getUniformLocation(prog,'uChromaDenoise'),
      uChromaSharpenMix: gl.getUniformLocation(prog,'uChromaSharpenMix'),
      uSheenAlpha: gl.getUniformLocation(prog,'uSheenAlpha'),
      uSheenSmooth: gl.getUniformLocation(prog,'uSheenSmooth'),
      uSheenThresh: gl.getUniformLocation(prog,'uSheenThresh'),
      uDetailAmt: gl.getUniformLocation(prog,'uDetailAmt'),
      uDetailScale: gl.getUniformLocation(prog,'uDetailScale'),
    };
    needsRebuild = false;
  }
  buildProgram();

  function passCountFor(factor){ return Math.round(Math.log2(factor)); }

  function makeTexture(){
    const t = gl.createTexture();
    gl.bindTexture(gl.TEXTURE_2D, t);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
    return t;
  }

  let srcTex = makeTexture(); // re-filled from srcCanvas every frame
  let fbo = null;
  let midTex = null, midW = 0, midH = 0; // ping-pong target, only used for 4x (2 passes)

  function renderFrame(){
    if(!enabledCb.checked || srcCanvas.width === 0 || srcCanvas.height === 0){
      requestAnimationFrame(renderFrame);
      return;
    }
    if(needsRebuild){
      try { buildProgram(); } catch(e){ timeEl.textContent = 'shader error: '+e.message; requestAnimationFrame(renderFrame); return; }
    }
    const t0 = performance.now();
    const factor = parseInt(factorSel.value, 10);
    const passes = passCountFor(factor);

    gl.useProgram(prog);
    gl.bindBuffer(gl.ARRAY_BUFFER, quad);
    gl.enableVertexAttribArray(aPos);
    gl.vertexAttribPointer(aPos, 2, gl.FLOAT, false, 0, 0);

    let curW = srcCanvas.width, curH = srcCanvas.height;

    // pass 0 always samples the live canvas directly
    gl.bindTexture(gl.TEXTURE_2D, srcTex);
    gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, srcCanvas);
    let readTex = srcTex;

    if(!fbo) fbo = gl.createFramebuffer();

    for(let p=0; p<passes; p++){
      const isLast = (p === passes-1);
      const dstW = curW*2, dstH = curH*2;

      if(isLast){
        if(outCanvas.width !== dstW || outCanvas.height !== dstH){
          outCanvas.width = dstW; outCanvas.height = dstH;
        }
        gl.bindFramebuffer(gl.FRAMEBUFFER, null);
        gl.viewport(0,0,dstW,dstH);
      } else {
        if(!midTex || midW !== dstW || midH !== dstH){
          if(midTex) gl.deleteTexture(midTex);
          midTex = makeTexture();
          gl.bindTexture(gl.TEXTURE_2D, midTex);
          gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, dstW, dstH, 0, gl.RGBA, gl.UNSIGNED_BYTE, null);
          midW = dstW; midH = dstH;
        }
        gl.bindFramebuffer(gl.FRAMEBUFFER, fbo);
        gl.framebufferTexture2D(gl.FRAMEBUFFER, gl.COLOR_ATTACHMENT0, gl.TEXTURE_2D, midTex, 0);
        gl.viewport(0,0,dstW,dstH);
      }

      gl.activeTexture(gl.TEXTURE0);
      gl.bindTexture(gl.TEXTURE_2D, readTex);
      gl.uniform1i(uLoc.uTex, 0);
      gl.uniform2f(uLoc.uSrcSize, curW, curH);
      gl.uniform2f(uLoc.uDstSize, dstW, dstH);
      // canvas-sourced texImage2D uploads top-down same as an <img>, so
      // pass 0 needs the flip; later passes read back from our own FBO
      // (already bottom-up) same as aups24.html's chained passes did.
      gl.uniform1f(uLoc.uFlipY, p === 0 ? 1.0 : 0.0);
      gl.uniform1f(uLoc.uPassIdx, p);
      gl.uniform1f(uLoc.uPassCount, passes);
      gl.uniform1f(uLoc.uEdgeSens, settings.es);
      gl.uniform1f(uLoc.uSharp0, settings.s0);
      gl.uniform1f(uLoc.uSharp1, settings.s1);
      gl.uniform1f(uLoc.uRingClamp, settings.rc);
      gl.uniform1f(uLoc.uBlendCurve, settings.dc);
      gl.uniform1f(uLoc.uGradRadius, settings.gr);
      gl.uniform1f(uLoc.uBicubicMix, settings.bm);
      gl.uniform1f(uLoc.uDenoise, settings.dn);
      gl.uniform1f(uLoc.uDenoiseRadius, settings.dr);
      gl.uniform1f(uLoc.uChromaDenoise, settings.cdn);
      gl.uniform1f(uLoc.uChromaSharpenMix, settings.csm);
      gl.uniform1f(uLoc.uSheenAlpha, settings.gl);
      gl.uniform1f(uLoc.uSheenSmooth, settings.gs);
      gl.uniform1f(uLoc.uSheenThresh, settings.gt);
      gl.uniform1f(uLoc.uDetailAmt, settings.ds);
      gl.uniform1f(uLoc.uDetailScale, settings.dsc);
      gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);

      if(!isLast){ readTex = midTex; curW = dstW; curH = dstH; }
    }
    gl.bindFramebuffer(gl.FRAMEBUFFER, null);

    timeEl.textContent = (performance.now()-t0).toFixed(1)+' ms/frame ('+passes+' pass'+(passes>1?'es':'')+')';
    requestAnimationFrame(renderFrame);
  }
  requestAnimationFrame(renderFrame);

  // ---- expose for eval scratchpad (see bottom of file) ----
  window.__AUPS_CTX = window.__AUPS_CTX || {};
  window.__AUPS_CTX.webgl = {
    gl, outCanvas, srcCanvas, settings, saveSettings, loadSettings,
    sliderIds, get srcTex(){ return srcTex; }
  };
})();
</script>

<script>
(function(){
  // ---- color grading: simple CSS filter on the output canvas (brightness/
  // contrast/saturation/hue), independent of the WebGL upscale pipeline.
  // Persisted to localStorage like the rest of the page's controls. ----
  const CG_LS = 'ffstream_colorGrade';
  const CG_OPEN_LS = 'ffstream_colorGradeOpen';
  const outCanvas = document.getElementById('aupsOut');
  const cgDetails = document.getElementById('cg-details');
  try{ cgDetails.open = localStorage.getItem(CG_OPEN_LS) === '1'; }catch(e){}
  cgDetails.addEventListener('toggle', ()=>{
    try{ localStorage.setItem(CG_OPEN_LS, cgDetails.open ? '1' : '0'); }catch(e){}
  });
  const cgEnabledCb = document.getElementById('cg-enabled');
  const cgResetBtn = document.getElementById('cg-reset');
  const cgSliders = {
    brightness: document.getElementById('cg-brightness'),
    contrast: document.getElementById('cg-contrast'),
    saturation: document.getElementById('cg-saturation'),
    hue: document.getElementById('cg-hue'),
  };
  const cgLabels = {
    brightness: document.getElementById('v-cg-brightness'),
    contrast: document.getElementById('v-cg-contrast'),
    saturation: document.getElementById('v-cg-saturation'),
    hue: document.getElementById('v-cg-hue'),
  };
  const CG_DEFAULTS = { enabled:false, brightness:100, contrast:100, saturation:100, hue:0 };

  function loadCG(){
    try{
      const raw = localStorage.getItem(CG_LS);
      if(!raw) return { ...CG_DEFAULTS };
      return { ...CG_DEFAULTS, ...JSON.parse(raw) };
    }catch(e){ return { ...CG_DEFAULTS }; }
  }
  function saveCG(state){
    try{ localStorage.setItem(CG_LS, JSON.stringify(state)); }catch(e){}
  }

  function applyCG(){
    if(cgEnabledCb.checked){
      const b = cgSliders.brightness.value, c = cgSliders.contrast.value,
            s = cgSliders.saturation.value, h = cgSliders.hue.value;
      outCanvas.style.filter = `brightness(${b}%) contrast(${c}%) saturate(${s}%) hue-rotate(${h}deg)`;
    } else {
      outCanvas.style.filter = '';
    }
    cgLabels.brightness.textContent = cgSliders.brightness.value;
    cgLabels.contrast.textContent = cgSliders.contrast.value;
    cgLabels.saturation.textContent = cgSliders.saturation.value;
    cgLabels.hue.textContent = cgSliders.hue.value;
  }

  function persistCG(){
    saveCG({
      enabled: cgEnabledCb.checked,
      brightness: +cgSliders.brightness.value,
      contrast: +cgSliders.contrast.value,
      saturation: +cgSliders.saturation.value,
      hue: +cgSliders.hue.value,
    });
  }

  const cgState = loadCG();
  cgEnabledCb.checked = cgState.enabled;
  cgSliders.brightness.value = cgState.brightness;
  cgSliders.contrast.value = cgState.contrast;
  cgSliders.saturation.value = cgState.saturation;
  cgSliders.hue.value = cgState.hue;
  applyCG();

  cgEnabledCb.addEventListener('change', ()=>{ applyCG(); persistCG(); });
  Object.values(cgSliders).forEach(sl=>{
    sl.addEventListener('input', ()=>{ applyCG(); persistCG(); });
  });
  cgResetBtn.addEventListener('click', ()=>{
    cgSliders.brightness.value = CG_DEFAULTS.brightness;
    cgSliders.contrast.value = CG_DEFAULTS.contrast;
    cgSliders.saturation.value = CG_DEFAULTS.saturation;
    cgSliders.hue.value = CG_DEFAULTS.hue;
    applyCG();
    persistCG();
  });

  // ---- expose for eval scratchpad (see bottom of file) ----
  window.__AUPS_CTX = window.__AUPS_CTX || {};
  window.__AUPS_CTX.colorGrade = { outCanvas, cgSliders, cgEnabledCb, applyCG, persistCG, loadCG };
})();
</script>

<script>
(function(){
  // ---- key overlay: parsed from pasted text, positioned absolutely over
  // #aupsOut, scaled from a reference canvas size onto whatever size
  // aupsOut actually renders at (the canvas resizes per output pass/
  // factor, so this is recomputed on every layout pass, not just on
  // import). Persisted to localStorage the same way everything else on
  // this page is. ----
  const KEYS_LS = 'ffstream_keysLayout_v2';
  const KEYS_REF_LS = 'ffstream_keysRefSize';

  const keysLayer = document.getElementById('keysLayer');
  const aupsWrap = document.getElementById('aupsWrap');
  const outCanvas = document.getElementById('aupsOut');
  const keysEnabledCb = document.getElementById('keysEnabledCb');
  const refWInput = document.getElementById('keysRefW');
  const refHInput = document.getElementById('keysRefH');
  const importText = document.getElementById('keysImportText');
  const importBtn = document.getElementById('keysImportBtn');
  const importMsg = document.getElementById('keysImportMsg');
  const clearAllBtn = document.getElementById('keysClearAll');
  const keysCountEl = document.getElementById('keysCount');
  const keysListEl = document.getElementById('keysList');

  let keys = []; // { id, x, y, label, opacity, size, color, downUrl, upUrl }
  let nextId = 1;

  function loadRefSize(){
    try{
      const raw = localStorage.getItem(KEYS_REF_LS);
      if(raw){ const s = JSON.parse(raw); if(s.w) refWInput.value = s.w; if(s.h) refHInput.value = s.h; }
    }catch(e){}
  }
  function saveRefSize(){
    try{ localStorage.setItem(KEYS_REF_LS, JSON.stringify({ w: parseFloat(refWInput.value)||2560, h: parseFloat(refHInput.value)||1080 })); }catch(e){}
  }
  loadRefSize();
  refWInput.addEventListener('change', ()=>{ saveRefSize(); layoutKeys(); });
  refHInput.addEventListener('change', ()=>{ saveRefSize(); layoutKeys(); });

  // ---- hardcoded initial keyset, used only the first time there's
  // nothing in localStorage yet. Once saved (import, delete, etc.),
  // localStorage is the source of truth and this is never consulted
  // again -- edits persist as normal. ----
  const DEFAULT_KEYS_TEXT = `1950 420
2 0.3 180 #00000F
http://100.121.250.119:5000/2/down
http://100.121.250.119:5000/2/up

2100 420
3 0.3 180 #00000F
http://100.121.250.119:5000/3/down
http://100.121.250.119:5000/3/up

2339 982
RBracket 0.3 180 #00000F
http://100.121.250.119:5000/RBracket/down
http://100.121.250.119:5000/RBracket/up

50 330
MUp 0.3 180 #00000F
http://100.121.250.119:5000/maccel?id=up&dx=0&dy=-30&accel=0.03&delay=30
http://100.121.250.119:5000/mstop?id=up

576 0
MDn 0.3 180 #00000F
http://100.121.250.119:5000/maccel?id=down&dx=0&dy=30&accel=0.03&delay=30
http://100.121.250.119:5000/mstop?id=down

751 25
MLf 0.3 180 #00000F
http://100.121.250.119:5000/maccel?id=left&dx=-30&dy=0&accel=0.03&delay=30
http://100.121.250.119:5000/mstop?id=left

0 330
MRg 0.3 180 #00000F
http://100.121.250.119:5000/maccel?id=right&dx=30&dy=0&accel=0.03&delay=30
http://100.121.250.119:5000/mstop?id=right

712 239
v 0.3 180 #00000F
http://100.121.250.119:5000/v/down
http://100.121.250.119:5000/v/up

2228 921
t 0.3 180 #00000F
http://100.121.250.119:5000/t/down
http://100.121.250.119:5000/t/up

2207 885
y 0.3 180 #00000F
http://100.121.250.119:5000/y/down
http://100.121.250.119:5000/y/up

700 0
MLf 0.3 180 #00000F
http://100.121.250.119:5000/leftclick/down
http://100.121.250.119:5000/leftclick/up

776 197
MRg 0.3 180 #00000F
http://100.121.250.119:5000/rightclick/down
http://100.121.250.119:5000/rightclick/up

2231 883
u 0.3 200 #00000F
http://100.121.250.119:5000/u/down
http://100.121.250.119:5000/u/up

738 111
b 0.3 200 #00000F
http://100.121.250.119:5000/b/down
http://100.121.250.119:5000/b/up

2287 944
i 0.3 200 #00000F
http://100.121.250.119:5000/i/down
http://100.121.250.119:5000/i/up

1800 600
a 0.3 200 #00000F
http://100.121.250.119:5000/a/down
http://100.121.250.119:5000/a/up

2478 864
j 0.3 200 #00000F
http://100.121.250.119:5000/j/down
http://100.121.250.119:5000/j/up

2314 904
k 0.3 200 #00000F
http://100.121.250.119:5000/k/down
http://100.121.250.119:5000/k/up

1950 600
d 0.3 200 #00000F
http://100.121.250.119:5000/d/down
http://100.121.250.119:5000/d/up

150 600
w 0.3 200 #00000F
http://100.121.250.119:5000/w/down
http://100.121.250.119:5000/w/up

150 750
s 0.3 200 #00000F
http://100.121.250.119:5000/s/down
http://100.121.250.119:5000/s/up

0 267
q 0.3 180 #00000F
http://100.121.250.119:5000/q/down
http://100.121.250.119:5000/q/up

65 268
e 0.3 180 #00000F
http://100.121.250.119:5000/e/down
http://100.121.250.119:5000/e/up

0 133
↑ 0.3 180 #00000F
http://100.121.250.119:5000/Up/down
http://100.121.250.119:5000/Up/up

70 132
↓ 0.3 180 #00000F
http://100.121.250.119:5000/Down/down
http://100.121.250.119:5000/Down/up

459 324
Esc 0.3 180 #00000F
http://100.121.250.119:5000/Esc/down
http://100.121.250.119:5000/Esc/up

2274 976
EscD🏃 0.3 180 #00000F
http://100.121.250.119:5000/Esc/down/100
https://sjsjsnsn.roselyn-nonfeeble-vanessa.ngrok-free.dev/Esc/up

512 311
c 0.3 180 #00000F
http://100.121.250.119:5000/c/down
http://100.121.250.119:5000/c/up

390 330
m 0.3 180 #00000F
http://100.121.250.119:5000/m/down
http://100.121.250.119:5000/m/up

621 271
⌫ 0.3 180 #00000F
http://100.121.250.119:5000/Backspace/down
http://100.121.250.119:5000/Backspace/up

714 46
Ent 0.3 180 #00000F
http://100.121.250.119:5000/Enter/down
http://100.121.250.119:5000/Enter/up

679 283
n🔥 0.3 180 #00000F
http://100.121.250.119:5000/n/down
http://100.121.250.119:5000/n/up

2310 955
PgDn 0.3 180 #00000F
http://100.121.250.119:5000/PgDn/down
http://100.121.250.119:5000/PgDn/up

628 0
f 0.3 180 #00000F
http://100.121.250.119:5000/f/down
http://100.121.250.119:5000/f/up

2249 888
aL 0.3 180 #00000F
http://100.121.250.119:5000/ArrowLeft/down
http://100.121.250.119:5000/ArrowLeft/up

2271 974
aR 0.3 180 #00000F
http://100.121.250.119:5000/ArrowRight/down
http://100.121.250.119:5000/ArrowRight/up

772 266
wSp✋🛑 0.3 180 #00000F
http://100.121.250.119:5000/w/up
http://100.sjaja121.250.119:5000/?key=m&action=up

133 59
iU 0.3 180 #00000F
http://100.121.250.119:5000/i/up
http://100.sjaja121.250.119:5000/?key=m&action=up

83 33
uU 0.3 180 #00000F
http://100.121.250.119:5000/u/up
http://100.sjaja121.250.119:5000/?key=m&action=up

61 84
uD 0.3 180 #00000F
http://100.121.250.119:5000/u/down
http://100.sjaja121.250.119:5000/?key=m&action=up

0 79
iD 0.3 180 #00000F
http://100.121.250.119:5000/i/down
http://100.sjaja121.250.119:5000/?key=m&action=up

772 326
wStrt🚀 0.3 180 #00000F
http://100.121.250.119:5000/w/down
http://100.sjaja121.250.119:5000/?key=m&action=up

2275 964
cr] 0.3 180 #00000F
http://100.121.250.119:5000/all/up
https://eeeefake.roselyn-nonfeeble-vanessa.ngrok-free.dev/]/up

2281 941
allc 0.3 180 #00000F
http://100.121.250.119:5000/all/up
http://100.121.250.119:5000/]/up

2323 873
au 0.3 180 #00000F
http://100.121.250.119:5000/a/up
https://100.sjaja121.250.119:5000/?key=m&action=up

2561 929
dp 0.3 180 #00000F
http://100.121.250.119:5000/d/up
http://kakaka./100.sjaja121.250.119:5000/?key=m&action=up

658 43
g 0.3 200 #00000F
http://100.121.250.119:5000/g/down
http://100.121.250.119:5000/g/up

1800 420
1 0.3 200 #00000F
http://100.121.250.119:5000/1/down
http://100.121.250.119:5000/1/up

151 352
1n 0.35 90 #ffffff
http://100.121.250.119:5000/1/down
http://100.121.250.119:5000/1/up

268 322
p 0.3 180 #00000F
http://100.121.250.119:5000/p/down
http://100.121.250.119:5000/p/up

194 330
aLeft 0.3 180 #00000F
http://100.121.250.119:5000/Left/down
http://100.121.250.119:5000/Left/up

331 330
aRight 0.3 180 #00000F
http://100.121.250.119:5000/Right/down
http://100.121.250.119:5000/Right/up`;

  function loadKeys(){
    try{
      const raw = localStorage.getItem(KEYS_LS);
      if(raw !== null){
        const parsed = JSON.parse(raw);
        if(Array.isArray(parsed)){
          keys = parsed;
          nextId = keys.reduce((m,k)=>Math.max(m, k.id||0), 0) + 1;
          return;
        }
      }
      // nothing saved yet (first run) -- seed from the hardcoded default
      const { parsed } = parseKeysText(DEFAULT_KEYS_TEXT);
      keys = parsed;
      saveKeys();
    }catch(e){ keys = []; }
  }
  function saveKeys(){
    try{ localStorage.setItem(KEYS_LS, JSON.stringify(keys)); }catch(e){}
  }

  // ---- parser: blocks of 4 non-blank lines, separated by blank line(s).
  // line1: "x y"
  // line2: "label opacity size #color" (color optional, label can contain
  //         emoji/spaces are NOT expected within it -- first token is label)
  // line3: down URL
  // line4: up URL
  function parseKeysText(text){
    const lines = text.split('\n').map(l => l.trim());
    const blocks = [];
    let cur = [];
    for(const line of lines){
      if(line === ''){
        if(cur.length) blocks.push(cur);
        cur = [];
      } else {
        cur.push(line);
      }
    }
    if(cur.length) blocks.push(cur);

    const parsed = [];
    const errors = [];
    for(const block of blocks){
      if(block.length < 4){
        errors.push('skipped incomplete block: ' + block.join(' | '));
        continue;
      }
      const [posLine, metaLine, downUrl, upUrl] = block;
      const posParts = posLine.split(/\s+/);
      if(posParts.length < 2){ errors.push('bad position line: ' + posLine); continue; }
      const x = parseFloat(posParts[0]), y = parseFloat(posParts[1]);
      if(isNaN(x) || isNaN(y)){ errors.push('bad position line: ' + posLine); continue; }

      const metaParts = metaLine.split(/\s+/);
      const label = metaParts[0] || '?';
      const opacity = metaParts[1] !== undefined ? parseFloat(metaParts[1]) : 0.3;
      const size = metaParts[2] !== undefined ? parseFloat(metaParts[2]) : 180;
      const color = metaParts[3] || '#00000F';

      parsed.push({
        id: nextId++,
        x, y, label,
        opacity: isNaN(opacity) ? 0.3 : opacity,
        size: isNaN(size) ? 180 : size,
        color,
        downUrl: downUrl || '',
        upUrl: upUrl || ''
      });
    }
    return { parsed, errors };
  }

  // ---- rendering: one absolutely-positioned button per key, scaled from
  // ref W/H onto outCanvas's current CSS size (not its pixel buffer size --
  // CSS size is what the overlay div actually occupies on screen). ----
  const keysUnlockedCb = document.getElementById('keysUnlockedCb');

  // key overlay size scale: ?k= in the URL overrides it, default 0.8 (80%
  // of each key's defined size). Keys stay anchored at the same x/y --
  // only their rendered width/height shrink or grow.
  const keyScaleParam = parseFloat(new URLSearchParams(location.search).get('k'));
  const KEY_SCALE = (!isNaN(keyScaleParam) && keyScaleParam > 0) ? keyScaleParam : 0.8;

  // same key overlay is rendered twice -- once onto #aupsOut (the primary
  // copy, draggable while unlocked) and once onto #v (the unupscaled
  // source, display+press only, same keys/positions, not draggable so two
  // layers can't fight over writing k.x/k.y at once).
  const keysLayerSrc = document.getElementById('keysLayerSrc');
  const vWrap = document.getElementById('vWrap');
  const srcCanvasEl = document.getElementById('v');

  function layoutKeysOnto(layer, wrap, canvasEl, draggable){
    layer.innerHTML = '';
    if(!keysEnabledCb.checked) return;
    const refW = parseFloat(refWInput.value) || 2560;
    const refH = parseFloat(refHInput.value) || 1080;
    const rect = canvasEl.getBoundingClientRect();
    const wrapRect = wrap.getBoundingClientRect();
    // canvas may be letterboxed inside its wrapper (object-fit:contain via
    // CSS "canvas{...object-fit:contain...}"), but canvas elements ignore
    // object-fit for their own intrinsic layout -- the canvas's CSS width is
    // 100% of the wrapper and height is auto-driven by its own width/height
    // attribute ratio, so rect IS the actual rendered box. Position keys
    // relative to the wrapper (the layer is 100%/100% of wrap).
    const offsetX = rect.left - wrapRect.left;
    const offsetY = rect.top - wrapRect.top;
    const scaleX = rect.width / refW;
    const scaleY = rect.height / refH;

    for(const k of keys){
      const btn = document.createElement('div');
      const w = k.size * scaleX * KEY_SCALE;
      const h = k.size * scaleY * KEY_SCALE;
      btn.textContent = k.label;
      btn.title = k.downUrl;
      btn.dataset.keyId = k.id;
      btn.style.cssText = `
        position:absolute;
        left:${offsetX + k.x*scaleX}px;
        top:${offsetY + k.y*scaleY}px;
        width:${w}px;
        height:${h}px;
        display:flex;align-items:center;justify-content:center;
        background:${k.color};
        opacity:${k.opacity};
        color:#fff;
        font-family:monospace;
        font-size:${Math.max(9, Math.min(w,h)*0.22)}px;
        border-radius:6px;
        border:1px solid rgba(255,255,255,0.4);
        pointer-events:auto;
        touch-action:none;
        user-select:none;
        -webkit-user-select:none;
        cursor:${(draggable && keysUnlockedCb.checked) ? 'grab' : 'pointer'};
        box-sizing:border-box;
        overflow:hidden;
        white-space:nowrap;
        text-overflow:ellipsis;
        ${(draggable && keysUnlockedCb.checked) ? 'outline:2px dashed #fff;outline-offset:2px;' : ''}
      `;
      wireKeyButton(btn, k, draggable);
      layer.appendChild(btn);
    }
  }

  function layoutKeys(){
    layoutKeysOnto(keysLayer, aupsWrap, outCanvas, true);
    layoutKeysOnto(keysLayerSrc, vWrap, srcCanvasEl, false);
    keysCountEl.textContent = keys.length ? (keys.length + ' key' + (keys.length>1?'s':'')) : '';
  }

  function fireUrl(url){
    if(!url) return;
    fetch(url, { mode: 'no-cors' }).catch(()=>{ /* no-cors: can't inspect result, fire-and-forget same as the real remote app */ });
  }

  function wireKeyButton(btn, k, draggable){
    let active = false;
    function down(e){
      e.preventDefault();
      if(active) return;
      active = true;
      btn.style.filter = 'brightness(1.6)';
      fireUrl(k.downUrl);
    }
    function up(e){
      if(!active) return;
      active = false;
      btn.style.filter = '';
      fireUrl(k.upUrl);
    }

    // ---- drag-to-reposition, only while unlocked. A small movement
    // threshold tells a drag apart from a tap: below it, pointerup still
    // fires the key's down/up URLs like a normal press (so unlocking
    // doesn't silently break testing a key while repositioning others).
    // While actually dragging, the real down/up URL fetches are skipped
    // entirely -- moving a key shouldn't also send input to the host. ----
    const DRAG_THRESHOLD_PX = 6;
    let dragging = false, moved = false, startX = 0, startY = 0, startLeft = 0, startTop = 0;

    function dragMove(e){
      if(!dragging) return;
      const dx = e.clientX - startX, dy = e.clientY - startY;
      if(!moved && Math.hypot(dx,dy) > DRAG_THRESHOLD_PX) moved = true;
      if(moved){
        btn.style.left = (startLeft + dx) + 'px';
        btn.style.top = (startTop + dy) + 'px';
      }
    }
    function dragEnd(e){
      if(!dragging) return;
      dragging = false;
      if(moved){
        // convert the button's final screen position back into
        // ref-coordinate space and persist it
        const refW = parseFloat(refWInput.value) || 2560;
        const refH = parseFloat(refHInput.value) || 1080;
        const rect = outCanvas.getBoundingClientRect();
        const wrapRect = aupsWrap.getBoundingClientRect();
        const offsetX = rect.left - wrapRect.left;
        const offsetY = rect.top - wrapRect.top;
        const scaleX = rect.width / refW;
        const scaleY = rect.height / refH;
        const btnRect = btn.getBoundingClientRect();
        const newLeft = btnRect.left - wrapRect.left;
        const newTop = btnRect.top - wrapRect.top;
        k.x = Math.round((newLeft - offsetX) / scaleX);
        k.y = Math.round((newTop - offsetY) / scaleY);
        saveKeys();
        renderKeysList();
      } else {
        // treated as a normal tap: fire the real press/release
        down(e);
        up(e);
      }
    }

    btn.addEventListener('pointerdown', (e)=>{
      btn.setPointerCapture(e.pointerId);
      if(draggable && keysUnlockedCb.checked){
        e.preventDefault();
        dragging = true; moved = false;
        startX = e.clientX; startY = e.clientY;
        startLeft = parseFloat(btn.style.left) || 0;
        startTop = parseFloat(btn.style.top) || 0;
      } else {
        down(e);
      }
    });
    btn.addEventListener('pointermove', dragMove);
    btn.addEventListener('pointerup', (e)=>{
      if(draggable && keysUnlockedCb.checked){ dragEnd(e); } else { up(e); }
    });
    btn.addEventListener('pointercancel', (e)=>{
      if(draggable && keysUnlockedCb.checked){ dragging = false; } else { up(e); }
    });
    btn.addEventListener('pointerleave', (e)=>{ if(!(draggable && keysUnlockedCb.checked) && e.buttons === 0) up(e); });
  }

  // ---- key list (for individual delete) ----
  function renderKeysList(){
    keysListEl.innerHTML = '';
    keys.forEach(k=>{
      const row = document.createElement('div');
      row.style.cssText = 'display:flex;gap:6px;align-items:center;';
      const del = document.createElement('button');
      del.textContent = '✕';
      del.style.cssText = 'background:#fde0d8;border:1px solid #c96;color:#132;font-family:monospace;padding:2px 8px;border-radius:3px;font-size:11px;cursor:pointer;';
      del.addEventListener('click', ()=>{
        keys = keys.filter(x=>x.id!==k.id);
        saveKeys();
        layoutKeys();
        renderKeysList();
      });
      const label = document.createElement('span');
      label.textContent = `${k.label}  (${k.x},${k.y})  ${k.downUrl}`;
      label.style.color = '#333';
      row.appendChild(del);
      row.appendChild(label);
      keysListEl.appendChild(row);
    });
  }

  importBtn.addEventListener('click', ()=>{
    const text = importText.value;
    if(!text.trim()){ importMsg.textContent = 'paste something first'; return; }
    const { parsed, errors } = parseKeysText(text);
    keys = keys.concat(parsed);
    saveKeys();
    layoutKeys();
    renderKeysList();
    importMsg.textContent = `imported ${parsed.length} key(s)` + (errors.length ? `, ${errors.length} skipped` : '');
    setTimeout(()=>{ importMsg.textContent = ''; }, 5000);
  });

  clearAllBtn.addEventListener('click', ()=>{
    if(!keys.length) return;
    keys = [];
    saveKeys();
    layoutKeys();
    renderKeysList();
  });

  keysEnabledCb.addEventListener('change', layoutKeys);
  keysUnlockedCb.addEventListener('change', layoutKeys);

  // ---- floating buttons (lock toggle, zoom in/out) that sit directly on
  // the upscaled canvas, so they're reachable in fullscreen where the
  // panels below aren't visible. All three can be dragged to a new spot
  // while unlocked, same drag-vs-tap threshold logic as the key buttons,
  // with each button's position persisted separately. ----
  const FLOAT_BTN_POS_LS = 'ffstream_floatBtnPos';
  function loadFloatBtnPositions(){
    try{
      const raw = localStorage.getItem(FLOAT_BTN_POS_LS);
      return raw ? JSON.parse(raw) : {};
    }catch(e){ return {}; }
  }
  function saveFloatBtnPositions(pos){
    try{ localStorage.setItem(FLOAT_BTN_POS_LS, JSON.stringify(pos)); }catch(e){}
  }
  let floatBtnPositions = loadFloatBtnPositions();

  function applyFloatBtnPosition(btn, id){
    const p = floatBtnPositions[id];
    if(p){
      btn.style.left = p.left + 'px';
      btn.style.top = p.top + 'px';
      btn.style.right = 'auto';
    }
  }
  function makeFloatBtnDraggable(btn, id, onTap, requireUnlock, ownerWrap, isUnlockedFn){
    const wrapForBtn = ownerWrap || aupsWrap;
    const checkUnlocked = isUnlockedFn || (()=>keysUnlockedCb.checked);
    const DRAG_THRESHOLD_PX = 6;
    let dragging = false, moved = false, startX = 0, startY = 0, startLeft = 0, startTop = 0;
    btn.addEventListener('pointerdown', (e)=>{
      if(requireUnlock && !checkUnlocked()) return;
      e.preventDefault();
      btn.setPointerCapture(e.pointerId);
      dragging = true; moved = false;
      startX = e.clientX; startY = e.clientY;
      const r = btn.getBoundingClientRect();
      const wrapRect = wrapForBtn.getBoundingClientRect();
      startLeft = r.left - wrapRect.left;
      startTop = r.top - wrapRect.top;
    });
    btn.addEventListener('pointermove', (e)=>{
      if(!dragging) return;
      const dx = e.clientX - startX, dy = e.clientY - startY;
      if(!moved && Math.hypot(dx,dy) > DRAG_THRESHOLD_PX) moved = true;
      if(moved){
        btn.style.left = (startLeft + dx) + 'px';
        btn.style.top = (startTop + dy) + 'px';
        btn.style.right = 'auto';
      }
    });
    btn.addEventListener('pointerup', (e)=>{
      if(!dragging) return;
      dragging = false;
      if(moved){
        floatBtnPositions[id] = { left: parseFloat(btn.style.left), top: parseFloat(btn.style.top) };
        saveFloatBtnPositions(floatBtnPositions);
      } else {
        onTap();
      }
    });
    btn.addEventListener('pointercancel', ()=>{ dragging = false; });
  }

  // lock/unlock -- AUPS canvas's lock icon reuses keysUnlockedCb (the real
  // drag-to-reposition gate for its draggable key layer) as before. The
  // source canvas's keys are never draggable, so its lock icon is its own
  // independent on/off state, only gating whether ITS float buttons
  // (itself + its zoom buttons) can be dragged to a new spot.
  const keysLockFloatBtn = document.getElementById('keysLockFloatBtn');
  const keysLockFloatBtnSrc = document.getElementById('keysLockFloatBtnSrc');
  let srcUnlocked = false;
  function updateLockFloatBtn(){
    keysLockFloatBtn.textContent = keysUnlockedCb.checked ? '🔓' : '🔒';
  }
  function updateLockFloatBtnSrc(){
    keysLockFloatBtnSrc.textContent = srcUnlocked ? '🔓' : '🔒';
  }
  function toggleLock(){
    keysUnlockedCb.checked = !keysUnlockedCb.checked;
    keysUnlockedCb.dispatchEvent(new Event('change'));
    updateLockFloatBtn();
  }
  function toggleLockSrc(){
    srcUnlocked = !srcUnlocked;
    updateLockFloatBtnSrc();
  }
  applyFloatBtnPosition(keysLockFloatBtn, 'lock');
  applyFloatBtnPosition(keysLockFloatBtnSrc, 'lockSrc');
  makeFloatBtnDraggable(keysLockFloatBtn, 'lock', toggleLock, false, aupsWrap);
  makeFloatBtnDraggable(keysLockFloatBtnSrc, 'lockSrc', toggleLockSrc, false, vWrap);
  keysUnlockedCb.addEventListener('change', updateLockFloatBtn);
  updateLockFloatBtn();
  updateLockFloatBtnSrc();

  // ---- zoom/pan crop of the fullscreen view, via CSS transform on
  // #aupsOut. Only meaningful while #aupsWrap is fullscreen -- outside
  // fullscreen the canvas is already shown at its natural fit, so the
  // transform is skipped (zoom level is still tracked/persisted either
  // way, it just isn't applied until fullscreen). Step size comes from
  // the ?z= URL param (e.g. ?z=0.25), default 0.1 per +/- press. ----
  const ZOOM_LS = 'ffstream_zoomLevel';
  const zoomParam = parseFloat(new URLSearchParams(location.search).get('z'));
  const ZOOM_STEP = (!isNaN(zoomParam) && zoomParam > 0) ? zoomParam : 0.07;
  const ZOOM_MIN = 0.1, ZOOM_MAX = Infinity;

  function loadZoom(){
    try{
      const raw = localStorage.getItem(ZOOM_LS);
      return raw ? parseFloat(raw) : 1.0;
    }catch(e){ return 1.0; }
  }
  function saveZoom(z){
    try{ localStorage.setItem(ZOOM_LS, String(z)); }catch(e){}
  }
  let zoomLevel = loadZoom();

  // zoom is applied identically to both canvases -- same shared zoomLevel,
  // each checked against its own wrap for "is this one the fullscreen one".
  function applyZoomTo(canvasEl, wrap){
    // fullscreenElement can in principle be reported on an ancestor/descendant
    // by some engines, so check "is wrap on the fullscreen path" rather
    // than requiring exact ===, which is more robust across browsers.
    const fsEl = document.fullscreenElement || document.webkitFullscreenElement || null;
    const inFullscreen = !!fsEl && (fsEl === wrap || wrap.contains(fsEl) || fsEl.contains(wrap));
    if(inFullscreen && zoomLevel !== 1.0){
      canvasEl.style.transform = `scale(${zoomLevel})`;
      canvasEl.style.transformOrigin = 'center center';
    } else {
      canvasEl.style.transform = '';
      canvasEl.style.transformOrigin = '';
    }
  }
  function applyZoom(){
    applyZoomTo(outCanvas, aupsWrap);
    applyZoomTo(srcCanvasEl, vWrap);
  }
  document.addEventListener('fullscreenchange', applyZoom);
  document.addEventListener('webkitfullscreenchange', applyZoom);
  applyZoom();

  const zoomInFloatBtn = document.getElementById('zoomInFloatBtn');
  const zoomOutFloatBtn = document.getElementById('zoomOutFloatBtn');
  const zoomInFloatBtnSrc = document.getElementById('zoomInFloatBtnSrc');
  const zoomOutFloatBtnSrc = document.getElementById('zoomOutFloatBtnSrc');
  applyFloatBtnPosition(zoomInFloatBtn, 'zoomIn');
  applyFloatBtnPosition(zoomOutFloatBtn, 'zoomOut');
  applyFloatBtnPosition(zoomInFloatBtnSrc, 'zoomInSrc');
  applyFloatBtnPosition(zoomOutFloatBtnSrc, 'zoomOutSrc');
  function zoomIn(){
    zoomLevel = Math.min(ZOOM_MAX, +(zoomLevel + ZOOM_STEP).toFixed(4));
    saveZoom(zoomLevel);
    applyZoom();
  }
  function zoomOut(){
    zoomLevel = Math.max(ZOOM_MIN, +(zoomLevel - ZOOM_STEP).toFixed(4));
    saveZoom(zoomLevel);
    applyZoom();
  }
  makeFloatBtnDraggable(zoomInFloatBtn, 'zoomIn', zoomIn, false, aupsWrap);
  makeFloatBtnDraggable(zoomOutFloatBtn, 'zoomOut', zoomOut, false, aupsWrap);
  makeFloatBtnDraggable(zoomInFloatBtnSrc, 'zoomInSrc', zoomIn, false, vWrap);
  makeFloatBtnDraggable(zoomOutFloatBtnSrc, 'zoomOutSrc', zoomOut, false, vWrap);

  // re-layout whenever either canvas resizes (AUPS writes new width/height
  // attributes on #aupsOut every time scale factor or source resolution
  // changes, and #v's attributes change whenever the decoded frame size
  // changes) -- ResizeObserver catches attribute-driven size changes same
  // as CSS-driven ones.
  const ro = new ResizeObserver(() => layoutKeys());
  ro.observe(outCanvas);
  ro.observe(srcCanvasEl);
  window.addEventListener('resize', layoutKeys);
  // entering/exiting fullscreen changes outCanvas's rendered box immediately
  // (object-fit:contain can letterbox differently than before), so force a
  // re-layout right on the transition rather than waiting on the observer.
  document.addEventListener('fullscreenchange', layoutKeys);
  document.addEventListener('webkitfullscreenchange', layoutKeys);

  loadKeys();
  layoutKeys();
  renderKeysList();

  // ---- expose for eval scratchpad (see bottom of file) ----
  window.__AUPS_CTX = window.__AUPS_CTX || {};
  window.__AUPS_CTX.keysZoom = {
    srcCanvasEl, outCanvas, aupsWrap, vWrap,
    get zoomLevel(){ return zoomLevel; }, zoomIn, zoomOut, applyZoom,
    layoutKeys, loadKeys, renderKeysList
  };
})();
</script>

<script>
(function(){
  // ---- simple notes field, localStorage-backed, no other logic depends on it ----
  const NOTES_LS = 'ffstream_notes';
  const NOTES_HEIGHT_LS = 'ffstream_notesHeight';
  const notesField = document.getElementById('notesField');
  try{ notesField.value = localStorage.getItem(NOTES_LS) || ''; }catch(e){}
  try{
    const h = localStorage.getItem(NOTES_HEIGHT_LS);
    if(h) notesField.style.height = h;
  }catch(e){}
  notesField.addEventListener('input', ()=>{
    try{ localStorage.setItem(NOTES_LS, notesField.value); }catch(e){}
  });
  // resize happens via native CSS resize handle, not an input event -- a
  // ResizeObserver catches drag-resize so the height persists too.
  new ResizeObserver(()=>{
    try{ localStorage.setItem(NOTES_HEIGHT_LS, notesField.style.height || notesField.offsetHeight + 'px'); }catch(e){}
  }).observe(notesField);
})();
</script>

<script>
(function(){
  // ---- eval scratchpad: experimental, off by default ----
  // Disabled unless ?e=1 is in the URL, so a broken/crashing eval doesn't
  // brick normal use of the page -- just drop the param to get back to a
  // plain page, no localStorage cleanup needed. The code itself always
  // persists to localStorage regardless of enabled state, so it survives
  // toggling ?e= on and off.
  const EVAL_LS = 'ffstream_evalCode';
  const EVAL_HEIGHT_LS = 'ffstream_evalHeight';
  const evalField = document.getElementById('evalField');
  const enabled = new URLSearchParams(location.search).get('e') === '1';

  try{ evalField.value = localStorage.getItem(EVAL_LS) || ''; }catch(e){}
  try{
    const h = localStorage.getItem(EVAL_HEIGHT_LS);
    if(h) evalField.style.height = h;
  }catch(e){}
  evalField.addEventListener('input', ()=>{
    try{ localStorage.setItem(EVAL_LS, evalField.value); }catch(e){}
  });
  new ResizeObserver(()=>{
    try{ localStorage.setItem(EVAL_HEIGHT_LS, evalField.style.height || evalField.offsetHeight + 'px'); }catch(e){}
  }).observe(evalField);

  if(!enabled){
    evalField.disabled = true;
    evalField.style.opacity = '0.5';
    evalField.placeholder = 'eval scratchpad (disabled -- add ?e=1 to URL to enable)';
    return;
  }

  evalField.placeholder = 'eval scratchpad (ENABLED -- runs on load and exposes full page state)';
  evalField.style.borderColor = '#c33';

  // Everything exported by the other IIFEs lands here. All of it is
  // pulled into local bindings right before eval() so the evaluated code
  // can reach them as plain identifiers via closure, not just as
  // properties of some context object.
  const CTX = window.__AUPS_CTX || {};
  const core = CTX.core || {};
  const webgl = CTX.webgl || {};
  const colorGrade = CTX.colorGrade || {};
  const keysZoom = CTX.keysZoom || {};

  function runEval(){
    const code = evalField.value;
    if(!code.trim()) return;
    try{
      // Direct (non-indirect) eval -- this is deliberate: it runs in THIS
      // function's scope, so core/webgl/colorGrade/keysZoom above are
      // reachable as plain identifiers from the eval'd code, same as any
      // other closure variable. Indirect eval ((0,eval)(code)) would run
      // in global scope instead and lose that access.
      const result = eval(code);
      console.log('[evalField] ok', result);
    }catch(err){
      console.error('[evalField] error', err);
    }
  }

  // Ctrl+Enter / Cmd+Enter inside the box re-runs it manually.
  evalField.addEventListener('keydown', (ev)=>{
    if((ev.ctrlKey || ev.metaKey) && ev.key === 'Enter'){
      ev.preventDefault();
      runEval();
    }
  });

  // Run once on load, after everything else has registered its exports.
  runEval();

  window.__AUPS_RUN_EVAL = runEval;
})();
</script>
</body>
</html>

```

# Appendix: Complete `ffserver-dumb.js` source

The complete server source supplied in the conversation, reproduced below.

```javascript
// ffserver-dumb.js — same protocol as ffserver.js (ffclient.html works
// unmodified, same /control/start|stop|restart|state routes, same single
// WS client eviction policy), but with ALL backpressure smoothing ripped
// out. Every ffmpeg stdout chunk is pushed to the client the instant it
// arrives. No sendQueue, no HIGH_WATER/LOW_WATER, no drain interval.
//
//   npm install ws
//   node ffserver-dumb.js [--port=7600] [--mode=buffer|drop]
//
// --mode=buffer (default): ws.send() on every chunk, no matter how big
//   ws.bufferedAmount gets. If the client can't keep up, Node's internal
//   send buffer just grows unbounded. This is the literal "send as fast
//   as possible" behavior with zero governor.
//
// --mode=drop: if ws.bufferedAmount is already over --dropAt (default
//   1MB) when a new chunk arrives, that chunk is skipped entirely (not
//   queued, just thrown away) instead of sent. Keeps memory bounded by
//   sacrificing data -- will corrupt the fmp4 stream (dropped bytes mid
//   moof/mdat) and likely stall decode until the next keyframe/fragment,
//   so this is a "does dropping even help" test mode, not a fix.

const http = require('http');
const path = require('path');
const fs = require('fs');
const { spawn } = require('child_process');
const WebSocket = require('ws');

const args = Object.fromEntries(
  process.argv.slice(2).map(a => {
    const i = a.indexOf('=');
    return i === -1 ? [a.replace(/^--/, ''), true] : [a.slice(2, i), a.slice(i + 1)];
  })
);
const PORT = parseInt(args.port || '7600', 10);
const MODE = (args.mode || 'push'); // 'push' (default): send every chunk immediately, no queue, no limit | 'drop': skip chunks if client is behind
const DROP_AT = parseInt(args.dropAt || (1024 * 1024), 10); // 1MB, only used in drop mode

function ts() { return new Date().toISOString().split('T')[1].replace('Z', ''); }
function log(...a) { console.log(`[${ts()}]`, ...a); }

log(`mode=${MODE}${MODE === 'drop' ? ` dropAt=${DROP_AT}` : ''}`);

// ================= ffmpeg process management =================

let ffmpegProc = null;
let lastCmd = '';

function splitCommand(cmd) {
  const parts = [];
  let cur = '';
  let quote = null;
  for (let i = 0; i < cmd.length; i++) {
    const c = cmd[i];
    if (quote) {
      if (c === quote) { quote = null; }
      else { cur += c; }
    } else if (c === '"' || c === "'") {
      quote = c;
    } else if (/\\s/.test(c)) {
      if (cur) { parts.push(cur); cur = ''; }
    } else {
      cur += c;
    }
  }
  if (cur) parts.push(cur);
  return parts;
}

function stopFfmpeg() {
  if (!ffmpegProc) return;
  log(`stopping ffmpeg (pid=${ffmpegProc.pid})`);
  const proc = ffmpegProc;
  ffmpegProc = null;
  try { proc.kill('SIGTERM'); } catch (e) { /* already dead */ }
}

// Stats only -- no behavior depends on these, just for /control/state.
let bytesSent = 0;
let bytesDropped = 0;
let chunksDropped = 0;
let lastStatAt = 0;
const STAT_LOG_INTERVAL_MS = 1000;

function startFfmpeg(cmd) {
  if (ffmpegProc) stopFfmpeg();
  lastCmd = cmd;
  bytesSent = 0;
  bytesDropped = 0;
  chunksDropped = 0;
  lastStatAt = 0;
  const argv = splitCommand(cmd);
  const exe = argv[0];
  const rest = argv.slice(1);
  log(`starting: ${exe} ${rest.join(' ')}`);

  const proc = spawn(exe, rest, { stdio: ['ignore', 'pipe', 'inherit'] });
  ffmpegProc = proc;

  // THE WHOLE POINT: no queue. Chunk arrives -> send it (or drop it),
  // right here, synchronously, nothing in between.
  proc.stdout.on('data', (chunk) => {
    if (!currentClient || currentClient.readyState !== WebSocket.OPEN) return;

    if (MODE === 'drop' && currentClient.bufferedAmount > DROP_AT) {
      // push mode never reaches here
      bytesDropped += chunk.length;
      chunksDropped++;
    } else {
      currentClient.send(chunk, { binary: true });
      bytesSent += chunk.length;
    }

    const now = Date.now();
    if (now - lastStatAt >= STAT_LOG_INTERVAL_MS) {
      lastStatAt = now;
      log(`sent=${bytesSent} dropped=${bytesDropped} (${chunksDropped} chunks) ws.bufferedAmount=${currentClient.bufferedAmount}`);
    }
  });

  proc.on('exit', (code, signal) => {
    log(`ffmpeg exited (code=${code}, signal=${signal})`);
    if (ffmpegProc === proc) ffmpegProc = null;
  });

  proc.on('error', (err) => {
    log(`ffmpeg spawn error: ${err.message}`);
    if (ffmpegProc === proc) ffmpegProc = null;
  });

  return proc;
}

// ================= single-client WebSocket (same as ffserver.js) =================

let currentClient = null;

const httpServer = http.createServer((req, res) => {
  const url = new URL(req.url, `http://${req.headers.host}`);
  const pathname = url.pathname;

  res.setHeader('Access-Control-Allow-Origin', '*');
  res.setHeader('Access-Control-Allow-Methods', 'GET, POST, OPTIONS');
  res.setHeader('Access-Control-Allow-Headers', 'Content-Type');
  res.setHeader('Access-Control-Max-Age', '86400');

  if (req.method === 'OPTIONS') {
    res.writeHead(204);
    res.end();
    return;
  }

  if (pathname === '/' && req.method === 'GET') {
    res.writeHead(200, { 'Content-Type': 'text/html; charset=utf-8' });
    res.end(CLIENT_HTML);
    return;
  }

  if (pathname === '/control/state' && req.method === 'GET') {
    sendJson(res, 200, {
      running: !!ffmpegProc,
      pid: ffmpegProc ? ffmpegProc.pid : null,
      cmd: lastCmd,
      hasClient: !!(currentClient && currentClient.readyState === WebSocket.OPEN),
      bufferedAmount: currentClient ? currentClient.bufferedAmount : null,
      mode: MODE,
      bytesSent,
      bytesDropped,
      chunksDropped,
    });
    return;
  }

  if (pathname === '/control/start' && req.method === 'POST') {
    readJsonBody(req).then((body) => {
      const cmd = (body.cmd || '').trim();
      if (!cmd) { sendJson(res, 400, { error: 'cmd is required' }); return; }
      startFfmpeg(cmd);
      sendJson(res, 200, { message: 'started', cmd });
    }).catch((e) => sendJson(res, 400, { error: `invalid JSON body: ${e.message}` }));
    return;
  }

  if (pathname === '/control/stop' && req.method === 'POST') {
    stopFfmpeg();
    sendJson(res, 200, { message: 'stopped' });
    return;
  }

  if (pathname === '/control/restart' && req.method === 'POST') {
    readJsonBody(req).then((body) => {
      const cmd = (body.cmd || lastCmd || '').trim();
      if (!cmd) { sendJson(res, 400, { error: 'cmd is required (none previously set)' }); return; }
      startFfmpeg(cmd);
      sendJson(res, 200, { message: 'restarted', cmd });
    }).catch((e) => sendJson(res, 400, { error: `invalid JSON body: ${e.message}` }));
    return;
  }

  res.writeHead(404, { 'Content-Type': 'text/plain' });
  res.end('Not Found');
});

function readJsonBody(req) {
  return new Promise((resolve, reject) => {
    let body = '';
    req.on('data', (chunk) => { body += chunk; });
    req.on('end', () => {
      if (!body) { resolve({}); return; }
      try { resolve(JSON.parse(body)); }
      catch (e) { reject(e); }
    });
    req.on('error', reject);
  });
}

function sendJson(res, statusCode, obj) {
  const body = JSON.stringify(obj);
  res.writeHead(statusCode, { 'Content-Type': 'application/json' });
  res.end(body);
}

const wss = new WebSocket.Server({ server: httpServer });

wss.on('connection', (ws, req) => {
  if (currentClient) {
    log('evicting previous client for new connection');
    try { currentClient.terminate(); } catch (e) { /* already gone */ }
  }
  currentClient = ws;
  log(`client connected: ${req.socket.remoteAddress}`);

  ws.on('close', () => {
    if (currentClient === ws) {
      currentClient = null;
      log('client disconnected');
    }
  });
  ws.on('error', () => {
    if (currentClient === ws) currentClient = null;
  });
});

// ================= inline HTML client (reuses ffclient.html as-is) =================
const CLIENT_HTML = fs.readFileSync(path.join(__dirname, 'ffclient.html'), 'utf8');

httpServer.listen(PORT, () => {
  log(`listening on 0.0.0.0:${PORT}`);
  log(`open http://<this-pc-ip>:${PORT}/ , paste an ffmpeg command, click Start`);
});
```
