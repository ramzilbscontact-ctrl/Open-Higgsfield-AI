# Rap Clip — ComfyUI Template

Pipeline 4 étapes pour générer un clip de rap cinématique dans ComfyUI :

1. **Keyframe (SDXL)** — portrait du rappeur en 9:16 (768×1280), prompt cinématique néon/pluie
2. **Animation (WAN 2.2 I2V)** — image-to-video, 81 frames @ 24 fps, mouvements head-bounce
3. **Lip-Sync (Infinite Talk)** — synchro labiale sur la piste rap
4. **Export (VHS VideoCombine)** — MP4 H.264 + audio AAC

## Fichier

`rap_clip_workflow.json` — à charger via **ComfyUI → Load** ou drag-and-drop dans le canvas.

## Custom nodes requis

Installe-les via [ComfyUI-Manager](https://github.com/ltdrdata/ComfyUI-Manager) :

| Node | Repo |
|---|---|
| `WanImageToVideo` / `WanModelLoader` | [ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper) |
| `InfiniteTalk` | [ComfyUI-InfiniteTalk](https://github.com/kijai/ComfyUI-InfiniteTalk) |
| `VHS_VideoCombine` | [ComfyUI-VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) |

## Modèles à télécharger

| Slot | Fichier | Dossier |
|---|---|---|
| Checkpoint SDXL | `sd_xl_base_1.0.safetensors` | `models/checkpoints/` |
| WAN 2.2 I2V 14B | `wan2.2_i2v_14B_fp16.safetensors` | `models/wan/` |
| Infinite Talk | `infinitetalk_v1.safetensors` | `models/infinitetalk/` |

## Inputs à fournir

- **Audio rap** : place ton fichier sous `ComfyUI/input/rap_track.wav` (ou modifie le node `LoadAudio`)
- **Prompt** : édite le node *Prompt — Rapper Portrait* pour personnaliser style/tenue/décor

## Tweaks rapides

- **Format paysage 16:9** → passe `EmptyLatentImage` à `1280×720`
- **Clip plus long** → augmente `length` du `WanImageToVideo` (81 → 161 frames ≈ 6.7 s)
- **Plus de mouvement** → monte le `cfg` WAN de `7.5` à `9.0` et ajoute des verbes d'action dans son prompt
- **Seed reproductible** → tous les seeds sont à `42 / fixed`, change-les pour des variations

## Alternatives modèles

- Remplace SDXL par **Flux.1-dev** pour un rendu plus photoréaliste (ajuste le sampler à `euler` / `simple`)
- Remplace WAN 2.2 par **Hunyuan Video I2V** ou **LTX Video** si tu préfères ces écosystèmes — la structure du graphe reste identique
- Remplace Infinite Talk par **LatentSync** ou **Sonic** pour d'autres styles de lip-sync
