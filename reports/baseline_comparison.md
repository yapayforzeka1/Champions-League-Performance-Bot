# Taban çizgisi karşılaştırması (2026/27) — İÇ ANALİZ, Telegram'a gönderilmez

Kilitli referanslar (sürüm 1): `home_1_0` (hep ev 1-0), `home_2_1` (hep ev 2-1), `fixed_margin_2_1` (modelin sonucu korunur, skoru 2-1 / 1-2 / 1-1 yapılır).

**Önemli:** Referanslar 3. haftaya kadar olan veriye bakılarak seçildi. Bu haftalar 'gözlenen' (iç-örnek) sayılır; adil test yalnızca sonraki haftalardır.

Karşılaştırma aynı maçlarda yapılır: model, yalnızca geçerli tahmin verdiği maçlarda referansla kıyaslanır. Fark = model ortalaması − referans ortalaması.

## Gözlenen haftalar (iç-örnek) — 49 maç

Tüm maçlarda sabit tahmin ortalamaları: home_1_0 3.06, home_2_1 2.98

### Referans: `home_1_0`

| Model | Maç | Ort. | Referans ort. | Fark | %95 aralık |
|---|---:|---:|---:|---:|---:|
| Gemini 3.6 Flash | 15 | 3.87 | 2.93 | +0.93 | [+0.13; +1.87] |
| Groq Qwen 3.6 27B | 16 | 3.75 | 2.88 | +0.88 | [-0.12; +2.00] |
| Groq Qwen 3.8 27B | 33 | 2.79 | 3.15 | -0.36 | [-1.52; +0.79] |
| Cloudflare Clef-omni | 33 | 2.12 | 3.15 | -1.03 | [-2.24; +0.24] |
| Cohere Command A+ | 41 | 3.41 | 3.46 | -0.05 | [-0.39; +0.29] |
| Groq GPT-OSS 120B | 48 | 2.92 | 3.12 | -0.21 | [-1.04; +0.67] |
| Konsensüs | 40 | 3.10 | 3.35 | -0.25 | [-1.10; +0.55] |

### Referans: `home_2_1`

| Model | Maç | Ort. | Referans ort. | Fark | %95 aralık |
|---|---:|---:|---:|---:|---:|
| Gemini 3.6 Flash | 15 | 3.87 | 3.20 | +0.67 | [-0.13; +1.60] |
| Groq Qwen 3.6 27B | 16 | 3.75 | 3.12 | +0.62 | [-0.38; +1.75] |
| Groq Qwen 3.8 27B | 33 | 2.79 | 2.91 | -0.12 | [-1.15; +0.91] |
| Cloudflare Clef-omni | 33 | 2.12 | 2.91 | -0.79 | [-1.94; +0.36] |
| Cohere Command A+ | 41 | 3.41 | 3.41 | +0.00 | [-0.34; +0.29] |
| Groq GPT-OSS 120B | 48 | 2.92 | 3.04 | -0.12 | [-0.88; +0.67] |
| Konsensüs | 40 | 3.10 | 3.25 | -0.15 | [-0.85; +0.55] |

### Referans: `fixed_margin_2_1`

| Model | Maç | Ort. | Referans ort. | Fark | %95 aralık |
|---|---:|---:|---:|---:|---:|
| Gemini 3.6 Flash | 15 | 3.87 | 4.00 | -0.13 | [-0.93; +0.67] |
| Groq Qwen 3.6 27B | 16 | 3.75 | 3.50 | +0.25 | [+0.00; +0.75] |
| Groq Qwen 3.8 27B | 33 | 2.79 | 2.85 | -0.06 | [-0.42; +0.24] |
| Cloudflare Clef-omni | 33 | 2.12 | 2.30 | -0.18 | [-0.61; +0.24] |
| Cohere Command A+ | 41 | 3.41 | 3.32 | +0.10 | [-0.10; +0.34] |
| Groq GPT-OSS 120B | 48 | 2.92 | 2.96 | -0.04 | [-0.25; +0.17] |

## Dış-örnek (adil test) — 48 maç

Tüm maçlarda sabit tahmin ortalamaları: home_1_0 2.04, home_2_1 2.17

### Referans: `home_1_0`

| Model | Maç | Ort. | Referans ort. | Fark | %95 aralık |
|---|---:|---:|---:|---:|---:|
| Gemini 3.6 Flash | 12 | 4.00 | 1.33 | +2.67 | [+1.33; +4.00] |
| Gemini 3.5 Flash-Lite | 27 | 2.96 | 2.30 | +0.67 | [-0.67; +1.93] |
| Groq Qwen 3.8 27B | 48 | 2.67 | 2.04 | +0.62 | [-0.46; +1.71] |
| Cloudflare Clef-omni | 48 | 2.67 | 2.04 | +0.62 | [-0.58; +1.83] |
| Cohere Command A+ | 46 | 2.17 | 2.13 | +0.04 | [-0.70; +0.83] |
| Groq GPT-OSS 120B | 46 | 3.04 | 1.91 | +1.13 | [-0.04; +2.35] |
| Konsensüs | 44 | 2.55 | 1.82 | +0.73 | [-0.27; +1.73] |

### Referans: `home_2_1`

| Model | Maç | Ort. | Referans ort. | Fark | %95 aralık |
|---|---:|---:|---:|---:|---:|
| Gemini 3.6 Flash | 12 | 4.00 | 1.33 | +2.67 | [+1.33; +4.00] |
| Gemini 3.5 Flash-Lite | 27 | 2.96 | 2.52 | +0.44 | [-0.96; +1.78] |
| Groq Qwen 3.8 27B | 48 | 2.67 | 2.17 | +0.50 | [-0.62; +1.62] |
| Cloudflare Clef-omni | 48 | 2.67 | 2.17 | +0.50 | [-0.79; +1.75] |
| Cohere Command A+ | 46 | 2.17 | 2.26 | -0.09 | [-0.96; +0.74] |
| Groq GPT-OSS 120B | 46 | 3.04 | 2.00 | +1.04 | [-0.22; +2.30] |
| Konsensüs | 44 | 2.55 | 1.95 | +0.59 | [-0.50; +1.64] |

### Referans: `fixed_margin_2_1`

| Model | Maç | Ort. | Referans ort. | Fark | %95 aralık |
|---|---:|---:|---:|---:|---:|
| Gemini 3.6 Flash | 12 | 4.00 | 4.50 | -0.50 | [-1.17; +0.00] |
| Gemini 3.5 Flash-Lite | 27 | 2.96 | 2.59 | +0.37 | [+0.00; +0.81] |
| Groq Qwen 3.8 27B | 48 | 2.67 | 2.67 | +0.00 | [-0.33; +0.38] |
| Cloudflare Clef-omni | 48 | 2.67 | 2.71 | -0.04 | [-0.42; +0.38] |
| Cohere Command A+ | 46 | 2.17 | 2.22 | -0.04 | [-0.22; +0.09] |
| Groq GPT-OSS 120B | 46 | 3.04 | 3.13 | -0.09 | [-0.52; +0.35] |
