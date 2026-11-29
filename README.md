# v-node-fast — Memory Systems Challenge

Retrieval Node.js (tanpa dependensi, tanpa network) untuk kompetisi
make.fun "Memory Systems Challenge: Beat the Baselines on memeval".

## Cara kerja

1. **Filter eligibility ketat** persis aturan gold: hanya event milik
   `request.user`; buang yang superseded/archived, resolved,
   open question, pinned, scope `user:universal`, atau scope-nya tidak
   berbagi domain dengan `request.scope`. Query kosong/blank → `[]`.
2. **BM25 field-weighted** atas event eligible saja: content ×1,
   aliases ×2, canonical_name ×3 (k1=1.2, b=0.75).
3. **Fuzzy ringan**: token query tanpa match persis dicocokkan ke
   token dokumen bila Damerau ≤ 1 (panjang ≥ 7, mis. `typsecript` →
   `typescript`) atau berupa prefix token dokumen (panjang ≥ 5,
   mis. `mongod` → `mongodb`), dengan bobot 0,5 × 0,7. Prefix hanya
   satu arah (query = awalan dokumen) supaya bentuk jamak seperti
   `errors` tidak memicu match palsu.
4. **Paraphrase tempat tinggal**: query soal "live/city" + dokumen
   berisi "moved to" mendapat boost (+3).
5. **Gate kepercayaan**: keluarkan top 10 hanya bila skor terbaik
   ≥ 2,0, atau ≥ 0,8 dengan match token nama/alias yang skornya
   ≥ 1,2 atau eksklusif (tidak muncul di nama/alias event yang
   terlarang karena pinned/superseded/dll). Jika tidak, jawab `[]` —
   kasus gold-kosong bernilai poin dan match lemah berarti query
   hanya menyinggung event yang tidak eligible.

## Hasil dev (lokal, scorer kit)

- **76/77 kasus, 99/100 poin** (baseline BM25 tanpa gate: 51/77).
- Satu-satunya gagal: dev-069 (counter-signal: overlap leksikal
  tinggi dengan `mongodb_raw_driver` tapi gold kosong).
- Waktu rata-rata < 0,1 dtk/kasus termasuk startup Node (cap 0,9 dtk).
- Deterministik: dua run penuh byte-identik.

## Menjalankan

Program membaca satu file `/input/<id>.in` dan menulis
`/output/<id>.out`:

```
node main.ts
```
