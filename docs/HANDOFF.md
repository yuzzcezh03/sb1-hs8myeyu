# LauncherScreen Logic System — Handoff

Versi: handoff-2025-09-04

## 0) Tujuan
Dokumen ini memastikan pengembang berikutnya bisa melanjutkan tanpa ambigu. Ikuti aturan di sini; jika ada celah, tambahkan hanya yang menjaga konsistensi sistem.

## 1) Ringkas Arsitektur
- **Logic-2 (placement/scale)**  
  - Input: `center{xPct,yPct}`, `scalePct`, `clampMode`.  
  - Untuk layer anim: **clampMode:"none"**.
- **Logic-2A (anchored rotate)**  
  - `pivot: "center" | "base"` (default: center, anti-jitter).  
  - `align: "vertical"` atau `"axis"` (sumbu green→blue).
- **Logic-3 (spin)**  
  - RPM absolut. Kombinasi dengan 2A: rotasi total = 2A + spin.
- **Logic-3A (orbit)**  
  - Orbit sekitar **green** (orbitPoint). Radius dari garis ke **blue** (orbitLineSource) jika valid; jika tidak, pakai `radiusPct`.  
  - Gerak orbit via **CSS transform translate3d**, bukan left/top.

## 2) Konstanta & Perf
- `ORBIT_EPS = 0.5` px: minimal jarak green↔blue untuk radius valid.  
- `DEFAULT_MAX_FPS = 60` per layer anim.  
- `SHOW_ORBIT_LINE_DEFAULT = false` (garis orbit memicu repaint).

## 3) File Kunci
- `LauncherScreen.tsx`  
  Mount Origin/TimeDriver/Composer. Overlay editor off (parkir).
- `LauncherScreenLogicTimeDriver.tsx`  
  `useTime()` beri `{ now, dt }`. Freeze saat tab hidden. Ada controls: paused, step, speedMultiplier.
- `LauncherScreenLogicLayerImage.tsx`  
  - Hitung orbit center/blue, init radius/θ0.  
  - Posisi base pakai left/top; offset orbit via `translate3d(dx,dy,0)`.  
  - 2A align axis opsional; spin absolute-time.  
  - `maxFps` gating per layer.
- `LauncherScreenLogicLayerImageHelper.tsx`  
  Hilfs: orbit/spin angle, utils numerik.
- `LauncherScreenLogic2ImageBasic.ts`  
  Placement/scale; hormati clampMode.  
- `LauncherScreenLogic2AAnchoredRotate.ts`  
  Rotasi anchored; transform-origin ke base/center.
- `LauncherScreenLogicConstants.ts`  
  Satu sumber kebenaran untuk EPS/FPS/flags.
- `LauncherScreenConfig{Schema,Defaults,Validator}.ts`  
  Schema & default & sanitasi + warning ringan.

## 4) Pola Implementasi WAJIB
- Anim = transform-only: `translate3d(-50%,-50%,0) + rotate(...)`.
- Jangan tulis `.toFixed()` untuk sudut di runtime transform (hindari stepping).
- Orbit line hanya untuk debug; matikan default.
- Saat param orbit/spin berubah, rebase phase supaya gerak kontinu (sudah dilakukan).

## 5) Contoh Layer (siap copy)
```ts
{
  id: "layer-vertical-orbit",
  path: "/Asset/BG/BG3.png",
  enabled: true,
  zHint: 14,
  logic2: { enabled: true, clampMode: "none", centerMode: "extendedPct", center: { xPct: 0, yPct: 0 }, scalePct: 30, minScalePct: 10, maxScalePct: 400, marginPct: 5, rounding: "round" },
  logic2A:{ enabled: true, rotationMode:"anchored", base:{ xPct:0, yPct:50 }, tip:{ xPct:0, yPct:-50 }, pivot:"center", align:"vertical" },
  logic3: { enabled: false, fullSpinPerMinute: 0, direction: "cw", maxFps: 60, easing:"linear", pivotSource:"logic2-center" },
  logic3A:{ enabled: true, fullOrbitPerMinute: 0.8, direction:"cw", radiusPct:20, orbitPoint:{ xPct:60, yPct:40 }, orbitLineSource:"none", startPhase:0, maxFps:60, showOrbitLine:false },
}
6) Checklist Sebelum Commit

 Layer anim pakai logic2.clampMode:"none".

 logic3/3A.maxFps diisi (default 60).

 Jika orbitLineSource="none", pastikan radiusPct > 0.

 Jika align:"axis", pastikan blue valid atau radius fallback masuk akal.

 Tidak ada perubahan left/top per frame selain base center.

 Lint/ts pass.

7) Roadmap Berikutnya

Timezone/Clock

Tambah opsi clock.sync: "device" | "utc" + utcOffsetMinutes.

Driver jam gunakan useTime() dan offset; role: hour/minute/second; mode sweep vs tick.

Effects Stack

Per-layer CSS filter: opacity, blur, brightness, contrast, saturate, grayscale, hue-rotate.

Urutan komposisi: image transform lalu filter; zIndexHint sudah ada.

Dev Controls (opsional)

Panel kecil: pause/play, step, speed slider.

Toggle via query ?dev=1 atau Ctrl+O.

8) Masalah Umum & Solusi

Orbit “diam”: green≈blue → aktifkan radiusPct atau geser blue; ORBIT_EPS menangani fallback.

“Getar” saat spin: pastikan pivot 2A center, pivotSource spin logic2-center, transform-only, maxFps=60.

Orbit patah-patah: jangan pakai dashed orbit line saat profiling.

9) Cara Minta Kode di Chat

“Ready to replace: <path file>” → balas 1 file lengkap.

Kalau file lebih dari ~250–300 baris, minta “pecah 2 file: core + helper.”

Sertakan komentar singkat di atas fungsi utama jika ada asumsi baru.

— end.