# jokipedia-ai-lab

Lab pengujian provider AI tahap Rp0 untuk AI Specialist Team.

- Halaman: GitHub Pages dari `index.html` repo ini.
- Backend: Cloudflare Worker `jokipedia-cors-proxy` (bukan `bot-wa`).
- API key provider **tidak** dimasukkan di halaman/GitHub/chat. Key khusus pengujian dimasukkan pemilik sebagai Cloudflare Secrets di Worker lab.
- Halaman hanya meminta `LAB_ACCESS_TOKEN` buatan pemilik; token yang sama dipasang sebagai secret `LAB_ACCESS_TOKEN` di Worker lab dan disimpan halaman hanya di localStorage perangkat.

## Nama secret yang dipasang di Worker `jokipedia-cors-proxy`

```text
LAB_ACCESS_TOKEN
NVIDIA_API_KEY
ZHIPU_API_KEY
MODELSCOPE_API_KEY
COHERE_API_KEY
GEMINI_API_KEY
GROQ_API_KEY
OPENROUTER_API_KEY
SEALION_API_KEY
KILO_API_KEY
SILICONFLOW_API_KEY
INFERWAY_API_KEY
GONKA_BROKER_API_KEY
SAMBANOVA_API_KEY
```

Cloudflare Workers AI memakai binding `AI`, tanpa API key.

## Aturan pengujian

1. Biaya Rp0: provider/model yang meminta top-up/saldo diklasifikasikan gugur.
2. Urutan prioritas: reasoning/halusinasi rendah, Bahasa Indonesia/Inggris, kuota gratis, kecepatan, multimodal.
3. Prompt awal sangat pendek dan tetap dari server untuk menghemat kuota.
4. Provider yang endpoint resminya belum terverifikasi ditandai perlu verifikasi dashboard; adapter-nya tidak mengarang endpoint.
5. Inferway berbeda dari Infery; Gonka Broker resmi di `gonkabroker.com`, bukan `gonka.broker`.
